# 47XXX — I²C EERAM (47L04/47C04/47L16/47C16)

**Manufacturer:** Microchip Technology  
**Category:** `memory`  
**Transports:** I²C  
**Datasheet:** `datasheets/memory/47xxx.pdf`  
**Spec:** `specs/memory/47xxx.md`

4/16 Kbit SRAM with EEPROM backup: SRAM speed and unlimited endurance, with automatic Store on power loss (VCAP capacitor), Hardware Store pin, and software Store/Recall commands.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C addresses | SRAM `0x50`/`0x52`/`0x54`/`0x56`; control registers `0x18`/`0x1A`/`0x1C`/`0x1E` |
| Size | 512 B (47X04) / 2048 B (47X16) |
| Supply | 2.7–3.6 V (47L), 4.5–5.5 V (47C) |
| I²C clock | up to 1 MHz |
| Store / Recall | ≤ 8 / 2 ms (47X04), ≤ 25 / 5 ms (47X16) |
| Control registers | STATUS `0x00`, COMMAND `0x55` (`0x33` store, `0xDD` recall) |

## Address table

The SRAM array and the control registers answer at separate I²C addresses; A2:A1 select both.

| A2 | A1 | SRAM address | Control address |
|----|----|--------------|-----------------|
| 0 | 0 | `0x50` | `0x18` |
| 0 | 1 | `0x52` | `0x1A` |
| 1 | 0 | `0x54` | `0x1C` |
| 1 | 1 | `0x56` | `0x1E` |

The SRAM is addressed with two bytes (big-endian), the control registers with one byte, so the SRAM connection needs `reg_bytes=2` and the control connection `reg_bytes=1`.

## Control registers

| Address | Name | Description |
|---------|------|-------------|
| `0x00` | STATUS | bit 7 AM (array modified), bits 4:2 BP (block protect), bit 1 ASE (Auto-Store enable), bit 0 EVENT (Hardware Store seen) |
| `0x55` | COMMAND | write `0x33` = Software Store, `0xDD` = Software Recall |

## Driver notes

- `*Minimal` only uses the SRAM address: `read_byte` / `write_byte`. SRAM writes need no delay or ACK polling.
- `*Full` adds sequential `read` / `write` / `fill` (split into chunks of at most 30 bytes), the STATUS accessors, `set_auto_store`, `set_block_protect`, `clear_event`, `store()` and `recall()`. It takes the array size (512 or 2048) and a second connection for the control address.
- Ranges that would wrap past the last address are rejected.
- A write to a block-protected address is NACKed by the chip. The C++ connection layer cannot report NACKs, so the C++ examples verify that the byte is unchanged instead.
- JVM classes are named `Eeram47xxxMinimal` / `Eeram47xxxFull` (class names cannot start with a digit).

## Quick start

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.memory._47xxx import EERAM47XXXFull

sram = I2CConnection(0x50, reg_bytes=2)
ctrl = I2CConnection(0x18, reg_bytes=1)
ram = EERAM47XXXFull(sram, size=512, control_connection=ctrl)
ram.write(0x0000, b'hello')
ram.store()                      # copy SRAM to EEPROM now
print(ram.read(0x0000, 5))
```

**C++ (Arduino)**
```cpp
#include <Periph.h>

I2CConnection sram(Wire, 0x50, nullptr, nullptr, 2);
I2CConnection ctrl(Wire, 0x18, nullptr, nullptr, 1);
EERAM47XXXFull ram(sram, 512, ctrl);

ram.writeByte(0x0000, 0x42);
Serial.println(ram.readByte(0x0000));
ram.store();
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { EERAM47XXXFull } = require('periph/src/chips/memory/_47xxx');

const sram = new I2CConnection(1, 0x50, null, null, 2);
const ctrl = new I2CConnection(1, 0x18, null, null, 1);
const ram = new EERAM47XXXFull(sram, 512, ctrl);
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::memory::Eeram47xxxMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut ram = Eeram47xxxMinimal::new(dev, 0x50, 512);
ram.write_byte(0x0000, 0x42).unwrap();
println!("{}", ram.read_byte(0x0000).unwrap());
```

**Go**
```go
sram, _ := connection.NewI2CConnectionWithWidth(1, 0x50, 2, nil, nil)
ctrl, _ := connection.NewI2CConnectionWithWidth(1, 0x18, 1, nil, nil)
ram, _ := memory.NewEERAM47XXXFull(sram, 512, ctrl)
ram.Write(0x0000, []byte("hello"))
ram.Store()
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.2.1
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.memory.Eeram47xxxFull;

try (var sram = new I2CConnection(1, 0x50, null, null, 2);
     var ctrl = new I2CConnection(1, 0x18, null, null, 1)) {
    var ram = new Eeram47xxxFull(sram, 512, ctrl);
    ram.writeByte(0x0000, 0x42);
    ram.store();
}
```

## Sigrok decoder

Decoder `47xxx` (`sigrok/47xxx/`) stacks on the `i2c` decoder and recognizes the SRAM addresses `0x50`/`0x52`/`0x54`/`0x56` and the control addresses `0x18`/`0x1A`/`0x1C`/`0x1E`. See [[Sigrok]] for installing and running decoders.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `mem-write` / `mem-read` | SRAM byte/sequential write, random/sequential/current-address read |
| Data | `ptr-write` | Address pointer set |
| Control | `status-write` / `status-read` | STATUS decoded into AM, BP, ASE, EVENT |
| Control | `command` | Software Store (`0x33`) / Recall (`0xDD`) |
| Warnings | `warning` | Invalid COMMAND or control register, address outside the array, wrap-around |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
