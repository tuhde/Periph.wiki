# Architecture

## Repository layout

```
specs/                  # Chip and transport specs (reference documentation)
  <category>/
  _template_chip.md
  _template_transport.md
  transport_i2c.md
  transport_spi.md
  transport_smbus.md
  transport_neopixel.md
datasheets/
  <category>/           # Mirrors specs/ category structure
python/
  periph/
    connection/         # i2c_micropython.py, i2c_circuitpython.py, i2c_linux.py, spi_*.py ...
    chips/
      <category>/       # One module per chip
  examples/
    <category>/<chip>/  # minimal.py, complete.py, demo.py
  uiflow1/
    <category>/<chip>/  # <chip>.json + one .py per block + generated <chip>.m5b — M5Stack UIFlow 1 Blockly custom blocks
  uiflow2/
    <category>/<chip>/  # <Chip>.py (annotated wrapper class) + <Chip>.m5b2 — M5Stack UIFlow 2 native custom blocks
  tests/
cpp/
  src/
    connection/         # I2CConnection.h + Linux/Zephyr/ESPIDF/PicoSDK/STM32Cube variants, SPI/UART/NeoPixel/HX711/SiPo/DHTxx equivalents
    chips/<category>/   # One header + source per chip, shared across all six C++ targets
  examples/
    arduino/<category>/<Chip>/    # minimal/, complete/, demo/  →  <tier>.ino (dir name = filename)
    linux/<category>/<Chip>/      # minimal/, complete/, demo/  →  main.cpp (built with g++ directly)
    zephyr/<category>/<Chip>/     # minimal/, complete/, demo/  →  main.cpp, CMakeLists.txt, prj.conf
    espidf/<category>/<Chip>/     # minimal/, complete/, demo/  →  CMakeLists.txt, main/CMakeLists.txt, main/main.cpp, sdkconfig.defaults
    picosdk/<category>/<Chip>/    # minimal/, complete/, demo/  →  CMakeLists.txt, src/main.cpp
    stm32cube/<category>/<Chip>/  # minimal/, complete/, demo/  →  CMakeLists.txt, Core/Src/main.cpp
  tests/<category>/
    <chip>_test/          # Arduino
    <chip>_test_linux/    # Linux GCC
    <chip>_test_zephyr/   # Zephyr RTOS
    <chip>_test_espidf/   # ESP-IDF
    <chip>_test_picosdk/  # Raspberry Pi Pico SDK
    <chip>_test_stm32cube/  # STM32Cube (NUCLEO-F411RE)
rust/
  periph/src/
    connection/         # embedded-hal wrappers (NeoPixel, etc.)
    chips/<category>/   # no_std, generic over embedded-hal 1.0 traits
  examples/
    linux/<category>/<chip>/            # minimal/, complete/, demo/  (in the Cargo workspace)
    embedded/esp32s3/<category>/<chip>/ # minimal/, complete/, demo/  (excluded from workspace; own toolchain)
  tests/<category>/
    <chip>_test/            # Linux integration test crate
    <chip>_test_esp32s3/    # ESP32-S3 smoke test (excluded from workspace)
go/
  periph/
    connection/         # Connection interface + <protocol>_linux.go / <protocol>_tinygo.go pairs
    chips/<category>/   # One file per chip
  examples/
    linux/<category>/<chip>/   # minimal/minimal.go, complete/complete.go, demo/demo.go
    tinygo/<category>/<chip>/  # same tiers, built with `tinygo build -target=pico-w`
  tests/<category>/
    <chip>_test/          # Linux host
    <chip>_test_tinygo/   # Raspberry Pi Pico W smoke test
nodejs/
  packages/
    periph/             # Plain JS driver package
      src/
        connection/
        chips/<category>/
      examples/<category>/<chip>/   # minimal.js, complete.js, demo.js
    node-red-contrib-periph-<category>/
      nodes/<chip>/     # <chip>.js + <chip>.html
      examples/<chip>/demo.json
rust/
  periph/src/
    connection/
    chips/<category>/   # no_std, generic over embedded-hal traits
  examples/<chip>_*/    # Linux host examples (one Cargo crate per tier)
  tests/<category>/<chip>_test/     # Linux integration test crate
jvm/
  periph-connection/    # Java connection library (Linux i2c-dev via FFM)
  periph-java/          # Java chip drivers
    src/main/java/it/uhde/periph/chips/<category>/
  periph-kotlin/        # Kotlin chip drivers
    src/main/kotlin/it/uhde/periph/chips/<category>/
  periph-groovy/        # Groovy chip drivers
    src/main/groovy/it/uhde/periph/chips/<category>/
  examples/
    java/<category>/<chip>/    # Minimal.java, Complete.java, Demo.java  (JBang scripts)
    kotlin/<category>/<chip>/  # Minimal.kt, Complete.kt, Demo.kt
    groovy/<category>/<chip>/  # Minimal.groovy, Complete.groovy, Demo.groovy
  tests/<category>/<chip>/     # <Chip>Test.java  (JBang script, Linux)
sigrok/
  <chip>/               # pd.py + __init__.py  (protocol decoder)
  tests/<chip>/         # <Chip>-Test.sr  (captured session for manual verification)
```

## Chip categories

| Directory | Covers |
|-----------|--------|
| `accelerometer` | Standalone accelerometers |
| `adc_dac` | ADC and DAC converters |
| `color` | Color sensors |
| `comms` | Wireless / wired communication modules |
| `display` | Display drivers |
| `environmental` | Combined temperature + humidity + pressure |
| `gas` | Gas sensors |
| `gnss` | GNSS / GPS modules |
| `gpio` | GPIO expanders |
| `gyroscope` | Standalone gyroscopes |
| `humidity` | Standalone humidity sensors |
| `imu` | Combined accelerometer + gyroscope |
| `io_expander` | IO expanders |
| `led` | LED drivers |
| `light` | Light and UV sensors |
| `magnetometer` | Magnetometers |
| `memory` | Memory chips (EEPROM, Flash, FRAM, SRAM) |
| `motor` | Motor drivers |
| `power` | Power management / monitoring |
| `pressure` | Standalone pressure sensors |
| `rfid` | RFID / NFC reader/writer modules |
| `rtc` | Real-time clocks |
| `temperature` | Standalone temperature sensors |
| `tof` | Time-of-flight / distance sensors |
| `other` | Anything that doesn't fit above |

## Minimal / Full pattern

Every chip is implemented in two stages:

| Stage | Class | Purpose |
|-------|-------|---------|
| **Minimal** | `<Chip>Minimal` | Primary use case only; sensible defaults baked in; no configuration required beyond the connection |
| **Full** | `<Chip>Full` | Complete chip functionality; extends Minimal — never duplicates |

`<Chip>Full` inherits `<Chip>Minimal` and adds the remaining methods. A user who only needs the primary measurement constructs `<Chip>Minimal`; a user who needs full configuration constructs `<Chip>Full`.

## Sharing code between sibling chips

Chips whose silicon differs only in constants or tables share one driver implementation, in all languages. Each chip still has its own module, class names, spec, wiki page, registry entry, UIFlow blocks, Node-RED node and examples; only the implementation is shared, and the public API is the same as if it were written out.

| Mechanism | Used for |
|-----------|----------|
| Subclass, type alias or const-generic struct in the larger sibling's module | LPS33HW → LPS22HB, MS5611 → MS5607, BMP180 → BMP085, AD5251 → AD5252, AD7705 → AD7706, VCNL4040 → VCNL4200, HDC1080 → HDC1008, HX710A/B → HX711 |
| Shared base parametrised on tables (result shift, rate table, limits) | ADS1013 / ADS1014 → ADS111x base (`_ads111x_base`) |
| Shared CRC module in `connection/` (`crc.py`, `crc.js`, `Crc.h`, `crc.go`, `crc.rs`, `Crc.java`) | Sensirion CRC-8 (0x31 / 0xFF), the 0x31 / 0x00 variant (Si7021, HTU21D-F, HTU31D), SMBus PEC, Trinamic UART CRC, Modbus CRC-16 |

A chip's public CRC helper (for example `crc8` in `sps30`) stays available under its old name.

## Connection abstraction

Every driver depends only on a connection interface — never on a concrete bus class. The interface exposes three operations:

| Operation | Description |
|-----------|-------------|
| `write(data)` | Send bytes to the device |
| `read(n)` | Receive n bytes from the device |
| `write_read(data, n)` | Write then read without releasing the bus (repeated start / CS hold) |

Chip drivers call only these three methods. Swapping I²C for SPI (or Linux for MicroPython) requires only changing which connection object is constructed — the driver code is unchanged.

### Connection implementations

**Python**
```python
from periph.connection.i2c_micropython   import I2CConnection  # machine.I2C
from periph.connection.i2c_circuitpython import I2CConnection  # busio.I2C
from periph.connection.i2c_linux         import I2CConnection  # /dev/i2c-N via smbus2
```

UIFlow 1 blocks ([[UIFlow-1]]) and UIFlow 2 blocks ([[UIFlow-2]]) are not a fourth connection implementation — the generated/wrapper code calls the same `periph.connection.<transport>_auto` factories, which resolve to the MicroPython classes above on M5Stack hardware.

**C++**
```cpp
#include "I2CConnection.h"         // Arduino Wire
#include "I2CConnectionLinux.h"    // Linux ioctl
#include "I2CConnectionZephyr.h"   // Zephyr RTOS I2C subsystem
#include "I2CConnectionESPIDF.h"   // ESP-IDF driver-ng i2c_master_dev_handle_t
#include "I2CConnectionPicoSDK.h"  // Raspberry Pi Pico SDK hardware_i2c
#include "I2CConnectionSTM32Cube.h" // STM32 HAL I2C_HandleTypeDef*
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');  // i2c-bus
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;  // implements embedded-hal I2c trait
// Driver is generic over any embedded-hal I2c impl
```

**JVM (Java / Kotlin / Groovy)**
```java
// Java
import it.uhde.periph.connection.I2CConnection;
try (var connection = new I2CConnection(1, 0x40)) { ... }
```
```kotlin
// Kotlin
import it.uhde.periph.connection.I2CConnection
I2CConnection(1, 0x40).use { connection -> ... }
```
```groovy
// Groovy
import it.uhde.periph.connection.I2CConnection
def connection = new I2CConnection(1, 0x40)
try { ... } finally { connection.close() }
```

The JVM connection library is a Java library (`periph-connection`) shared by all three languages. It accesses `/dev/i2c-N` directly via the Java FFM API (no native libraries required). All methods throw `IOException` on bus error.


## Errors and failures

A failed bus transfer, a missing chip or a chip that does not finish in time is reported to the caller, never by terminating the program. Each language does it its own way:

| Language | How a failure is reported |
|----------|---------------------------|
| Python | Exception |
| C++ | NaN, `0` or `false`, depending on the signature. Drivers whose init can fail have `initialized()`; measurement reads fail while it is `false` |
| Node.js | Rejected promise. A failed init in the constructor rejects the next async method call. Timeouts have `err.code === 'ETIMEDOUT'` |
| Rust | `Err`. Drivers that can fail for reasons other than the bus use `periph::error::ChipError` or a driver error type |
| Go | `error`. Timeouts match `errors.Is(err, periph.ErrTimeout)` |
| Java / Kotlin / Groovy | Exception |

### Background failures in Node.js

Interrupt poll timers, edge handlers and `asGpio()` facades have no caller to reject to. A bus failure there is stored in `chip.lastError`, and `chip.onError` is called if you assign it (at most once per second). Polling continues. The Node-RED nodes pass these errors on with `node.error()`.

```javascript
chip.onError = (err) => console.error('background error:', err.message);
await chip.onInterrupt((status) => console.log(status));
```

## Examples

Three tiers per chip per language:

| Tier | File | Class | Purpose |
|------|------|-------|---------|
| minimal | `minimal.{py,js,rs,go,ino,cpp}` / `Minimal.{java,kt,groovy}` | `*Minimal` | Construct, read primary values in a loop |
| complete | `complete.*` | `*Full` | Every method exercised |
| demo | `demo.*` | `*Full` | Real-world scenario with contextual comments |

**Node-RED** has one example per chip — `demo.json` only (an importable flow). No minimal or complete flows.

**Sigrok decoders** have no tiered examples — a decoder covers all registers by definition.

See `EXAMPLES.md` in the repository root for run instructions per language and platform.

### Comment system

Each tier adds to the one below:

- **All tiers** — trailing signature comment on each call: `# verb phrase, (params) → type unit`
- **Complete adds** — second line explaining what the call does internally
- **Demo adds** — multi-line block comment at each logical section boundary

## Specs as documentation

The spec file (`specs/<category>/<chip>.md`) is the single source of truth: register maps, bit fields, initialization sequences, conversion formulas, and the full API surface. Source files carry inline documentation (docstrings / Doxygen / JSDoc / Rust `///` / Javadoc / KDoc / Groovydoc) derived from the spec. No separate `docs/` directory exists.
