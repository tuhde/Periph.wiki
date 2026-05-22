# Testing

Hardware tests run on all supported platforms and produce identical output: one `PASS`/`FAIL` line per check and a final `===DONE: N passed, N failed===` line.

Exit codes: 0 = all passed, 1 = any failure, 2 = test did not complete.

---

## Quick start

1. Copy the testconfig example for your platform(s):
   ```bash
   cp cpp/testconfig.example         cpp/testconfig
   cp cpp/testconfig_zephyr.example  cpp/testconfig_zephyr
   cp python/testconfig.example      python/testconfig
   cp nodejs/testconfig.example      nodejs/testconfig
   cp rust/testconfig.example        rust/testconfig
   cp rust/testconfig_esp32s3.example rust/testconfig_esp32s3
   ```
2. Fill in your board's values (pins, port, bus number).
3. Run the relevant runner:
   ```bash
   cpp/test_arduino.sh    power/ina226
   cpp/test_linux.sh      power/ina226
   cpp/test_zephyr.sh     power/ina226
   python/test_mp.sh      power/ina226
   python/test_cp.sh      power/ina226
   python/test_linux.sh   power/ina226
   nodejs/test.sh         power/ina226
   rust/test_linux.sh     power/ina226
   rust/test_esp32s3.sh   power/ina226
   I2C_BUS=1 I2C_ADDR=0x40 jbang jvm/tests/power/ina226/Ina226Test.java
   ```

`testconfig` files are gitignored — never commit them.

The JVM test needs no config file — pass `I2C_BUS` and `I2C_ADDR` directly as environment variables. The sigrok decoder has no automated runner; verification is manual in PulseView (see [Sigrok decoders](#sigrok-decoders) below).

---

## Compile-only checks (no hardware needed)

```bash
cpp/test_arduino.sh  --compile-only power/ina226
cpp/test_linux.sh    --compile-only power/ina226
cpp/test_zephyr.sh   --compile-only power/ina226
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

**Runner:** `jbang <Chip>Test.java` (no shell runner script)  
**Prerequisites:** JBang, Java 22+, Pi4J native libraries on Raspberry Pi

| Variable | Description |
|----------|-------------|
| `I2C_BUS` | I²C bus number (default `1`) |
| `I2C_ADDR` | Device address in hex (default chip-specific) |

Tests run directly on Raspberry Pi hardware. No config file — pass variables inline:

```bash
I2C_BUS=1 I2C_ADDR=0x40 jbang jvm/tests/power/ina226/Ina226Test.java
```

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
