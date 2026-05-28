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
    transport/          # i2c_micropython.py, i2c_circuitpython.py, i2c_linux.py, spi_*.py ...
    chips/
      <category>/       # One module per chip
  examples/
    <category>/<chip>/  # minimal.py, complete.py, demo.py
  tests/
cpp/
  src/
    transport/          # I2CTransport.h, I2CTransportLinux.h, I2CTransportZephyr.h, SPI variants
    chips/<category>/   # One header + source per chip
  examples/
    <Chip>_Minimal/     # .ino (Arduino; dir name = filename)
    <Chip>_Complete/
    <Chip>_Demo/
    <Chip>_Minimal_Zephyr/  # src/main.cpp, CMakeLists.txt, prj.conf  (Zephyr)
    <Chip>_Complete_Zephyr/
    <Chip>_Demo_Zephyr/
nodejs/
  packages/
    periph/             # Plain JS driver package
      src/
        transport/
        chips/<category>/
      examples/<category>/<chip>/   # minimal.js, complete.js, demo.js
    node-red-contrib-periph-<category>/
      nodes/<chip>/     # <chip>.js + <chip>.html
      examples/<chip>/demo.json
rust/
  periph/src/
    transport/
    chips/<category>/   # no_std, generic over embedded-hal traits
  examples/<chip>_*/    # Linux host examples (one Cargo crate per tier)
  tests/<category>/<chip>_test/     # Linux integration test crate
jvm/
  periph-transport/     # Java transport library (Linux i2c-dev via FFM)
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
| **Minimal** | `<Chip>Minimal` | Primary use case only; sensible defaults baked in; no configuration required beyond the transport |
| **Full** | `<Chip>Full` | Complete chip functionality; extends Minimal — never duplicates |

`<Chip>Full` inherits `<Chip>Minimal` and adds the remaining methods. A user who only needs the primary measurement constructs `<Chip>Minimal`; a user who needs full configuration constructs `<Chip>Full`.

## Transport abstraction

Every driver depends only on a transport interface — never on a concrete bus class. The interface exposes three operations:

| Operation | Description |
|-----------|-------------|
| `write(data)` | Send bytes to the device |
| `read(n)` | Receive n bytes from the device |
| `write_read(data, n)` | Write then read without releasing the bus (repeated start / CS hold) |

Chip drivers call only these three methods. Swapping I²C for SPI (or Linux for MicroPython) requires only changing which transport object is constructed — the driver code is unchanged.

### Transport implementations

**Python**
```python
from periph.transport.i2c_micropython   import I2CTransport  # machine.I2C
from periph.transport.i2c_circuitpython import I2CTransport  # busio.I2C
from periph.transport.i2c_linux         import I2CTransport  # /dev/i2c-N via smbus2
```

**C++**
```cpp
#include "I2CTransport.h"         // Arduino Wire
#include "I2CTransportLinux.h"    // Linux ioctl
#include "I2CTransportZephyr.h"   // Zephyr RTOS I2C subsystem
```

**Node.js**
```js
const { I2CTransport } = require('periph/src/transport/i2c');  // i2c-bus
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;  // implements embedded-hal I2c trait
// Driver is generic over any embedded-hal I2c impl
```

**JVM (Java / Kotlin / Groovy)**
```java
// Java
import it.uhde.periph.transport.I2CTransport;
try (var transport = new I2CTransport(1, 0x40)) { ... }
```
```kotlin
// Kotlin
import it.uhde.periph.transport.I2CTransport
I2CTransport(1, 0x40).use { transport -> ... }
```
```groovy
// Groovy
import it.uhde.periph.transport.I2CTransport
def transport = new I2CTransport(1, 0x40)
try { ... } finally { transport.close() }
```

The JVM transport is a Java library (`periph-transport`) shared by all three languages. It accesses `/dev/i2c-N` directly via the Java FFM API (no native libraries required). All methods throw `IOException` on bus error.


## Examples

Three tiers per chip per language:

| Tier | File | Class | Purpose |
|------|------|-------|---------|
| minimal | `minimal.{py,js,rs}` / `Minimal.{java,kt,groovy}` / `<Chip>_Minimal.ino` | `*Minimal` | Construct, read primary values in a loop |
| complete | `complete.*` / `Complete.*` / `<Chip>_Complete.ino` | `*Full` | Every method exercised |
| demo | `demo.*` / `Demo.*` / `<Chip>_Demo.ino` | `*Full` | Real-world scenario with contextual comments |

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
