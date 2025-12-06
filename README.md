# Argos SMD Simple Example

A simple example application demonstrating the use of the [Argos SMD driver](https://github.com/arribada/argos-smd-driver-zephyr) with Zephyr RTOS.

## Prerequisites

- A working Zephyr development environment (see [Zephyr Getting Started Guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html))
- An Adafruit Feather nRF52840 (or compatible board)
- An Argos SMD module connected via UART

## Adding the Driver to Your Zephyr Installation

There are two ways to add the Argos SMD driver to your existing Zephyr workspace:

### Option 1: Add to West Manifest (Recommended)

Edit your `zephyrproject/zephyr/west.yml` to include the driver as a project:

```yaml
manifest:
  remotes:
    - name: zephyrproject-rtos
      url-base: https://github.com/zephyrproject-rtos
    - name: arribada
      url-base: https://github.com/arribada

  projects:
    - name: zephyr
      remote: zephyrproject-rtos
      revision: main
      import: true

    - name: argos-smd-driver-zephyr
      remote: arribada
      revision: main
      path: modules/argos-smd-driver-zephyr

  self:
    path: my-application
```

Then run:

```bash
west update
```

### Option 2: Clone and Symlink Manually

```bash
# Clone the driver repository
cd ~/zephyrproject
git clone https://github.com/arribada/argos-smd-driver-zephyr.git

# Create a symlink in the modules directory
ln -s ~/zephyrproject/argos-smd-driver-zephyr ~/zephyrproject/modules/argos-smd-driver-zephyr
```

## Using the Driver in Your Application

### CMakeLists.txt

Add the module path before `find_package(Zephyr)`:

```cmake
cmake_minimum_required(VERSION 3.13.1)

# Add the Argos SMD driver module
list(APPEND ZEPHYR_EXTRA_MODULES ${CMAKE_CURRENT_SOURCE_DIR}/../../modules/argos-smd-driver-zephyr)

find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(my_app LANGUAGES C)

target_sources(app PRIVATE src/main.c)
```

### prj.conf

Enable the driver and its dependencies:

```ini
# Required for the Argos SMD driver
CONFIG_SERIAL=y
CONFIG_UART_INTERRUPT_DRIVEN=y
CONFIG_ARGOS_SMD=y

# Optional: enable logging
CONFIG_LOG=y
```

### Device Tree Overlay

Create a board overlay (e.g., `boards/adafruit_feather_nrf52840.overlay`):

```dts
&uart0 {
    status = "okay";
    current-speed = <9600>;

    argossmd {
        compatible = "arribada,argossmd";
    };
};
```

### Application Code

```c
#include <zephyr/kernel.h>
#include <zephyr/device.h>
#include <argos-smd/argos_smd.h>

static void argos_callback(uint8_t *buf, size_t size, void *user_data)
{
    printk("Received: %.*s\n", (int)size, buf);
}

int main(void)
{
    const struct device *argos = DEVICE_DT_GET_ONE(arribada_argossmd);

    if (!device_is_ready(argos)) {
        printk("Argos SMD device not ready\n");
        return -1;
    }

    argos_smd_set_callback(argos, argos_callback, NULL);

    /* Query device info */
    argos_read_ping(argos);
    argos_read_firmware_version(argos);

    /* Send a message */
    argos_send_message(argos, "FFFFFFFF");

    return 0;
}
```

## Building and Flashing

```bash
cd ~/zephyrproject/zephyr/argos-smd-simple

# Activate your Python virtual environment
source ~/zephyrproject/.venv/bin/activate

# Build
west build -b adafruit_feather_nrf52840 .

# Flash
west flash
```

## Hardware Connection

Connect the Argos SMD module to your board's UART pins as configured in the overlay:

| Argos SMD | nRF52840 Feather |
|-----------|------------------|
| TX        | P0.24 (RX)       |
| RX        | P0.25 (TX)       |
| GND       | GND              |
| VCC       | 3.3V             |

## Available API Functions

See the [driver header](https://github.com/arribada/argos-smd-driver-zephyr/blob/main/include/argos-smd/argos_smd.h) for the complete API:

- `argos_read_ping()` - Check device connectivity
- `argos_read_firmware_version()` - Get firmware version
- `argos_read_address()` - Get device address
- `argos_read_serial_number()` - Get serial number
- `argos_send_message()` - Send an Argos message
- `argos_set_*()` - Configuration functions
- `argos_smd_set_callback()` - Register async response handler

## License

Apache-2.0
