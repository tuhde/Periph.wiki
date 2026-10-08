# I²C Discovery

Scan an I²C bus and find out which of the library's supported chips are connected, without knowing the wiring in advance.

- **Spec:** `specs/feature_i2c_discovery.md` (issue #128)
- **Registry:** `registry/chips.json` — one entry per I²C chip: addresses, identity register, probe safety. The per-language tables are generated from it (`node registry/scripts/generate.js`).
- **Host targets only.** MicroPython, CircuitPython, Arduino, Zephyr, ESP-IDF, Pico SDK, STM32Cube and TinyGo already know their wiring at build time and don't carry the registry.

## How it works

1. **Scan** every address `0x08`–`0x77`: an SMBus quick write, or a read byte on `0x30`–`0x37` / `0x50`–`0x5F` (EEPROM ranges) and on adapters without quick-write support — the same policy as `i2cdetect`. An address claimed by a kernel driver (`EBUSY`) counts as present and is flagged.
2. **Look up** the candidates the registry lists for each address.
3. **Confirm** by reading each candidate's identity register once. A chip is `identified` only when exactly **one** candidate matches.

Anything else is reported as `candidates` — and that is a final answer, not an error:

| Situation | Result |
|---|---|
| ID register matches one chip | `identified` = that chip |
| ID matches several chips (LPS22DF / LPS28DFW both read `0xB4`) | `candidates` = those chips |
| Nothing matches, ID-less chips share the address (DS3231 / PCF8523) | `candidates` = the ID-less chips |
| Only one chip lists the address but has no ID register (AS5600) | `candidates` = `[as5600]`, not identified |
| No registry chip lists the address | `candidates` = `[]` (present but unknown) |

### Write-sensitive chips

Reading an identity register means writing the register address first. For chips without a register pointer (PCF8574/75, PCF8591, MCP4725/28, PCF8576, RDA5807M, AHT21, ADE7953, NEO-6) that byte is data or a command. If any candidate at an address is one of these, `discover()` does **not** probe it and reports `probe_skipped_reason = write_sensitive_candidate`. Pass `active=True` to probe anyway; it may change those chips' outputs.

### 24AA02UID aliases

The 24AA02UID ignores A2:A0 and answers on all of `0x50`–`0x57`. When the whole block responds it is reported as one device at `0x50` with `aliases` = `0x51`–`0x57`. The 24AA025UID (eight choosable addresses, no driver here) looks the same when all eight addresses are populated, so such a block lists both `24aa02uid` and `24aa025uid` as candidates.

## Quick start

**Python**
```python
from periph.discovery import discover
for dev in discover(1):                 # bus 1 = /dev/i2c-1
    print(hex(dev.address), dev.identified or dev.candidates)
```

**C++ (Linux)**
```cpp
#include "Discovery.h"
for (const auto& d : periph::discovery::discover(1))
    printf("0x%02X %s\n", d.address, d.identified.c_str());
```

**Node.js**
```js
const { discover } = require('periph/src/discovery/discovery');
for (const dev of await discover(1)) console.log(dev.address, dev.identified || dev.candidates);
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
let mut i2c = I2cdev::new("/dev/i2c-1")?;
for d in periph::discovery::discover(&mut i2c, false)? { println!("{:#04x} {:?}", d.address, d.identified); }
```

**Go**
```go
devices, _ := discovery.Discover(1, false)
for _, d := range devices { fmt.Printf("0x%02X %q\n", d.Address, d.Identified) }
```

**Java**
```java
for (var d : Discovery.discover(1, false)) System.out.printf("0x%02X %s%n", d.address(), d.identified());
```

## Platform matrix

| Language | Target | Entry points |
|---|---|---|
| Python | Linux (`smbus2`) | `scan`, `scan_detailed`, `discover` — `periph/discovery.py` |
| C++ | Linux GCC | `scan`, `scanDetailed`, `discover` — `cpp/src/discovery/` |
| Node.js | Linux (`i2c-bus`) | `scan`, `scanDetailed`, `discover` — `src/discovery/discovery.js` |
| Rust | Linux (`linux-embedded-hal`) | `scan`, `scan_detailed`, `discover` — `periph::discovery` (`std` feature) |
| Go | Linux | `Scan`, `ScanDetailed`, `Discover` — `go/periph/discovery` |
| Java | Linux (FFM) | `Discovery.scan`, `Discovery.discover`; `I2CBus` in `periph-connection` — Java only |
| Kotlin / Groovy | — | Call the Java class from JBang |

## Adding a chip

Every new I²C chip needs an entry in `registry/chips.json`. Run `node registry/scripts/generate.js` and commit the generated tables; CI fails when an entry is missing or the tables are stale. See [[Adding-a-Chip]].
