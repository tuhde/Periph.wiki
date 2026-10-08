# Testing

Hardware tests run on all supported platforms and produce identical output: one `PASS`/`FAIL` line per check and a final `===DONE: N passed, N failed===` line.

Exit codes: 0 = all passed, 1 = any failure, 2 = test did not complete.

---

## Quick start

1. Copy the testconfig example for your platform(s):
   ```bash
   cp cpp/testconfig.example         cpp/testconfig
   cp cpp/testconfig_zephyr.example  cpp/testconfig_zephyr
   cp cpp/testconfig_espidf.example  cpp/testconfig_espidf
   cp cpp/testconfig_picosdk.example cpp/testconfig_picosdk
   cp cpp/testconfig_stm32cube.example cpp/testconfig_stm32cube
   cp python/testconfig.example      python/testconfig
   cp nodejs/testconfig.example      nodejs/testconfig
   cp rust/testconfig.example        rust/testconfig
   cp rust/testconfig_esp32s3.example rust/testconfig_esp32s3
   cp jvm/testconfig.example          jvm/testconfig
   ```
2. Fill in your board's values (pins, port, bus number).
3. Run the relevant runner:
   ```bash
   cpp/test_arduino.sh    power/ina226
   cpp/test_linux.sh      power/ina226
   cpp/test_zephyr.sh     power/ina226
   cpp/test_espidf.sh     power/ina226
   cpp/test_picosdk.sh    power/ina226
   cpp/test_stm32cube.sh  accelerometer/adxl345
   python/test_mp.sh      power/ina226
   python/test_cp.sh      power/ina226
   python/test_linux.sh   power/ina226
   nodejs/test.sh         power/ina226
   rust/test_linux.sh     power/ina226
   rust/test_esp32s3.sh   power/ina226
   jvm/test.sh            power/ina226
   ```

`testconfig` files are gitignored — never commit them.

The JVM test needs no config file — pass `I2C_BUS` and `I2C_ADDR` directly as environment variables. The sigrok decoder has no automated runner; verification is manual in PulseView (see [Sigrok decoders](#sigrok-decoders) below).

---

## Compile-only checks (no hardware needed)

```bash
cpp/test_arduino.sh  --compile-only power/ina226
cpp/test_linux.sh    --compile-only power/ina226
cpp/test_zephyr.sh   --compile-only power/ina226
cpp/test_espidf.sh   --compile-only power/ina226
cpp/test_picosdk.sh  --compile-only power/ina226
cpp/test_stm32cube.sh --compile-only accelerometer/adxl345
rust/test_linux.sh   --compile-only power/ina226
```

---

## Platform reference

### Arduino

**Runner:** `cpp/test_arduino.sh`  
**Prerequisites:** `arduino-cli`, `pyserial`

**Config:** `cpp/testconfig`

| Variable | Description |
|----------|-------------|
| `FQBN` | Full board FQBN, e.g. `esp32:esp32:esp32s3:CDCOnBoot=cdc` |
| `PORT` | Serial port, e.g. `/dev/ttyACM0` |
| `I2C_SDA` / `I2C_SCL` | GPIO pin numbers |
| `I2C_FREQ` | I²C clock in Hz (default 400000) |

Compiles, uploads, and reads serial output. Add `:CDCOnBoot=cdc` to the ESP32-S3 FQBN so `Serial` maps to the USB CDC port.

---

### Linux GCC

**Runner:** `cpp/test_linux.sh`  
**Prerequisites:** `g++` (C++17), `linux/i2c-dev.h`

**Config:** `cpp/testconfig` — only `LINUX_I2C_BUS` and `I2C_ADDR` are used.

Builds a native binary and runs it directly on the host. No board required.

---

### MicroPython

**Runner:** `python/test_mp.sh`  
**Prerequisites:** `mpremote`

**Config:** `python/testconfig`

| Variable | Description |
|----------|-------------|
| `MP_PORT` | Serial port or `auto` |
| `MP_I2C_ID` | `machine.I2C` bus ID |
| `MP_SDA` / `MP_SCL` | GPIO pin numbers |
| `MP_I2C_FREQ` | I²C clock in Hz |
| `I2C_ADDR` | Device I²C address |

Uses `mpremote mount` — the `periph` library is imported from the host filesystem. Nothing is written to the board.

---

### CircuitPython

**Runner:** `python/test_cp.sh`  
**Prerequisites:** `pyserial`, CIRCUITPY USB drive mounted

**Config:** `python/testconfig`

| Variable | Description |
|----------|-------------|
| `CP_PORT` | Serial port or `auto` |
| `CP_SDA` / `CP_SCL` | Pin expressions, e.g. `board.IO1` |
| `I2C_ADDR` | Device I²C address |

Copies `periph/` to `<CIRCUITPY>/lib/periph`, executes via raw REPL, then removes the files. Compatible with CircuitPython 10+.

---

### Linux Python

**Runner:** `python/test_linux.sh`  
**Prerequisites:** `smbus2`

**Config:** `python/testconfig` — only `LINUX_I2C_BUS` and `I2C_ADDR` are used.

Runs directly on the host. No board required.

---

### Node.js

**Runner:** `nodejs/test.sh`  
**Prerequisites:** Node.js, `npm install` from `nodejs/`

**Config:** `nodejs/testconfig`

| Variable | Description |
|----------|-------------|
| `I2C_BUS` | `/dev/i2c-N` bus number |
| `I2C_ADDR` | Device I²C address (hex) |

Runs directly on the host. No board required.

---

### Zephyr RTOS

**Runner:** `cpp/test_zephyr.sh`  
**Prerequisites:** `west`, Zephyr workspace (`ZEPHYR_BASE` set)

**Config:** `cpp/testconfig_zephyr`

| Variable | Description |
|----------|-------------|
| `ZEPHYR_BOARD` | Board identifier, e.g. `nrf52840dk/nrf52840` |
| `ZEPHYR_PORT` | Serial port for reading output |
| `I2C_ADDR` | Device I²C address (hex) |
| `SERIAL_TIMEOUT` | Seconds to wait (default 20) |

Calls `west build`, `west flash`, then reads serial. Uses `DT_NODELABEL(i2c0)` by default. For boards with a different I²C node label, add a board overlay at `cpp/tests/<category>/<chip>_test_zephyr/boards/<board>.overlay`.

---

### ESP-IDF

**Runner:** `cpp/test_espidf.sh`  
**Prerequisites:** ESP-IDF ≥5.3, CI builds with v6.1 (`IDF_PATH` exported or `export.sh` sourced), `idf.py` on `PATH`, `pyserial`

**Config:** `cpp/testconfig_espidf`

| Variable | Description |
|----------|-------------|
| `IDF_TARGET` | Target chip — `esp32` (default), `esp32s2`, `esp32s3`, `esp32c3`, `esp32c6`, `esp32h2` |
| `ESPIDF_PORT` | USB-CDC serial port |
| `I2C_ADDR` | Device I²C address (hex) |
| `SERIAL_TIMEOUT` | Seconds to wait (default 20) |

Builds each test as a standalone ESP-IDF project, flashes with `idf.py -p <port> flash`, and reads the USB-CDC serial output. Default I²C pins are `GPIO21` SDA / `GPIO22` SCL on `I2C_NUM_0`; SPI uses `MOSI=GPIO13`, `SCK=GPIO14` on `SPI2_HOST`.

---

### Raspberry Pi Pico SDK

**Runner:** `cpp/test_picosdk.sh`  
**Prerequisites:** pico-sdk (`PICO_SDK_PATH` set or auto-discovered), `picotool` on `PATH`, `pyserial`

**Config:** `cpp/testconfig_picosdk`

| Variable | Description |
|----------|-------------|
| `PICO_SDK_PATH` | Path to a local pico-sdk checkout (auto-discovered if unset) |
| `PICO_BOARD` | Board identifier — `pico` (RP2040, default), `picow`, `pico2`, `pico2_w` |
| `PICOSDK_PORT` | USB-CDC serial port |
| `I2C_ADDR` | Device I²C address (hex) |
| `SERIAL_TIMEOUT` | Seconds to wait (default 20) |

Builds each test as a standalone pico-sdk CMake project, flashes the resulting UF2 via `picotool load -x`, and reads the USB-CDC serial output. Default I²C pins are `GP4` SDA / `GP5` SCL on `i2c0`; SPI uses `GP3` MOSI on `spi0`.

---

### STM32Cube (NUCLEO-F411RE)

**Runner:** `cpp/test_stm32cube.sh`  
**Prerequisites:** `arm-none-eabi-gcc`, `cmake`, a local STM32CubeF4 checkout with its CMSIS-device and HAL-driver submodules (`STM32CUBE_FW_PATH`, see `TOOLCHAINS.md`), `st-flash` (`stlink-tools`), `pyserial`, a NUCLEO-F411RE connected by USB

**Config:** `cpp/testconfig_stm32cube` (or `--board nucleo-f411re`)

| Variable | Description |
|----------|-------------|
| `STM32CUBE_FW_PATH` | Path to a local STM32CubeF4 checkout (or export it in the environment) |
| `STM32CUBE_PORT` | ST-LINK virtual COM port, e.g. `/dev/ttyACM0` |
| `I2C_ADDR` | Device I²C address (hex) |
| `SERIAL_TIMEOUT` | Seconds to wait (default 20) |

Builds each test as a standalone bare-metal CMake project, flashes the `.bin` to `0x8000000` with `st-flash`, and reads the ST-LINK virtual COM port at 115200 baud. Default wiring: I2C1 on `PB8` SCL / `PB9` SDA (Arduino header D15 / D14); SPI1 on `PA5` SCK / `PA6` MISO / `PA7` MOSI with CS on `PB6`; USART2 (`PA2` / `PA3`) is the ST-LINK serial port. Edit the file-scope init functions at the top of the per-chip `main.cpp` to change pins.

---

### Rust (Linux)

**Runner:** `rust/test_linux.sh`  
**Prerequisites:** `cargo` (stable), `i2c-dev` kernel module

**Config:** `rust/testconfig`

| Variable | Description |
|----------|-------------|
| `I2C_BUS` | Bus number for `/dev/i2c-N` |
| `I2C_ADDR` | Device I²C address (hex) |

Builds with `cargo build --release` and runs on the host.

---

### Rust (ESP32-S3)

**Runner:** `rust/test_esp32s3.sh`  
**Prerequisites:** `espup`, `cargo-espflash`, `pyserial`

**Config:** `rust/testconfig_esp32s3`

| Variable | Description |
|----------|-------------|
| `ESP32S3_PORT` | Serial port, e.g. `/dev/ttyACM0` |
| `I2C_ADDR` | Device I²C address (hex) |
| `SERIAL_TIMEOUT` | Seconds to wait (default 20) |

Builds with the `esp` toolchain, flashes via `cargo espflash flash`, and reads serial output. The ESP32-S3 test crate is standalone (not in the workspace) because it requires the `esp` toolchain.

---

### JVM

**Runner:** `jvm/test.sh`  
**Prerequisites:** JBang, Java 22+

**Config:** `jvm/testconfig`

| Variable | Description |
|----------|-------------|
| `I2C_BUS` | I²C bus number (default `1`) |
| `I2C_ADDR` | Device address in hex (default chip-specific) |

Runs JBang scripts directly on the host via Linux i2c-dev (FFM). No board required. Tests are in `jvm/tests/<category>/<chip>/` as `<Chip>Test.java` (or `.kt` / `.groovy`).

JBang resolves Maven dependencies on first run. The test file is a self-contained JBang script (`///usr/bin/env jbang "$0" "$@" ; exit $?`); it can also be run with `./Ina226Test.java` after `chmod +x`.

---

### Sigrok decoders

**Runner:** PulseView (manual)  
**Prerequisites:** PulseView with the decoder installed

1. Open `sigrok/tests/<chip>/<Chip>-Test.sr` in PulseView.
2. Add the chip's decoder stacked on the `I2C` decoder.
3. Confirm that register annotations match the expected values.

The `.sr` session file is committed alongside the decoder. No automated runner exists.

---

## Writing tests for a new chip

See [[Adding-a-Chip]] for file paths and test output format requirements. Use INA226 as the reference implementation.
