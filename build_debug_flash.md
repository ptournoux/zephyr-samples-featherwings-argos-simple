# Building, Flashing, and Debugging

This guide explains how to build, flash, and debug the Adafruit Feather nRF52840 for the Argos SMD simple example.

## Important: USB Port Limitations

The Adafruit Feather nRF52840's USB port is **only for serial communication** (USB CDC ACM). Unlike development kits, the Feather **does not include an onboard debugger/programmer** (such as J-Link or DAPLink).

To flash and debug the Feather as you are used to, you need an external debug probe connected via the SWD pins. Note that this is also possible to use the bootloader in USB mode to flash the firmware but this not as convenient and does not allow debugging.

## Hardware Setup

### Required Equipment

- Adafruit Feather nRF52840
- External debug probe (e.g., nRF52840-DK, J-Link, or other SWD-compatible debugger)
- [10-pin SWD/JTAG IDC cable](https://www.adafruit.com/product/1675) (ARM Cortex-M standard pinout)

### Using an nRF52840-DK as Debug Probe

The nRF52840-DK has an onboard J-Link debugger that can be used to program external boards.

#### Wiring

Connect the 10-pin SWD cable between the nRF52840-DK's "Debug out" connector and the Feather's SWD header:

| Signal | nRF52840-DK (Debug out) | Feather SWD Header |
|--------|-------------------------|-------------------|
| SWDIO  | Pin 2                   | SWDIO             |
| SWCLK  | Pin 4                   | SWCLK             |
| GND    | Pin 3, 5, or 9          | GND               |
| VTref  | Pin 1                   | 3.3V (optional)   |
| RESET  | Pin 10                  | RST (optional)    |

**Note:** The Feather's SWD pins are located on the short edge of the board near the USB connector.

#### Power Options

- Power the Feather via its USB port, or
- Power via LiPo battery, or
- Use VTref from the debug probe (if supported)

## Building

```bash
cd ~/zephyrproject/zephyr/argos-smd-simple

# Activate Python virtual environment
source ~/zephyrproject/.venv/bin/activate

# Build the application
west build -b adafruit_feather_nrf52840 .

# Rebuild from scratch (if needed)
west build -b adafruit_feather_nrf52840 . --pristine
```

## Flashing

### Using J-Link (via nRF52840-DK or standalone)

```bash
west flash
```

This automatically detects the J-Link debugger and flashes the firmware.

### Specifying a Specific J-Link

If you have multiple debug probes connected:

```bash
# List connected J-Links
JLinkExe -commanderscript /dev/null

# Flash using a specific serial number
west flash --snr <JLINK_SERIAL_NUMBER>
```

### Using nrfjprog

Alternatively, use Nordic's command-line tools:

```bash
nrfjprog --program build/zephyr/zephyr.hex --sectorerase --verify --reset
```

## Debugging

### Using west debug (GDB + J-Link)

```bash
west debug
```

This starts a GDB session connected to the target via J-Link GDB Server.

### Common GDB Commands

```gdb
(gdb) break main          # Set breakpoint at main
(gdb) continue            # Run until breakpoint
(gdb) next                # Step over
(gdb) step                # Step into
(gdb) print variable      # Print variable value
(gdb) info registers      # Show CPU registers
(gdb) backtrace           # Show call stack
```

### Using VS Code

For a graphical debugging experience, install the Cortex-Debug extension and create `.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug (J-Link)",
            "type": "cortex-debug",
            "request": "launch",
            "servertype": "jlink",
            "cwd": "${workspaceFolder}",
            "executable": "${workspaceFolder}/build/zephyr/zephyr.elf",
            "device": "nRF52840_xxAA",
            "interface": "swd",
            "runToEntryPoint": "main",
            "svdFile": "${env:ZEPHYR_BASE}/../modules/hal/nordic/nrfx/mdk/nrf52840.svd"
        }
    ]
}
```

## Viewing Logs

### Option 1: RTT (Real-Time Transfer)

RTT provides high-speed logging through the debug probe without using a UART:

```bash
west rtt
```

Or use J-Link RTT Viewer:

```bash
JLinkRTTViewerExe
```

### Option 2: USB CDC Serial

The application is configured to use USB CDC ACM for console output. Connect the Feather's USB port to your computer:

```bash
# Find the serial port
ls /dev/ttyACM*

# Connect using screen, minicom, or picocom
picocom -b 115200 /dev/ttyACM0
```

**Note:** The USB CDC console only works after the application has booted and initialized USB.

## Troubleshooting

### "No J-Link found"

- Check USB connection to the debug probe
- Verify J-Link drivers are installed
- Try `JLinkExe` to test connectivity

### "Target not found" or "Cannot connect"

- Verify SWD cable connections (especially SWDIO, SWCLK, GND)
- Check that the Feather is powered
- Try holding the RESET button while starting the flash

### Flash verification failed

- Ensure the target is not write-protected
- Try a full chip erase: `nrfjprog --eraseall`

### USB CDC not appearing

- Wait a few seconds after boot for USB enumeration
- Check `dmesg` for USB errors
- Verify USB cable supports data (not charge-only)
