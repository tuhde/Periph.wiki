# 24AA02UID — 2K EEPROM with 32-bit unique serial number

**Manufacturer:** Microchip Technology  
**Category:** `memory`  
**Transports:** I²C  
**Datasheet:** `datasheets/memory/24aa02uid.pdf`  
**Spec:** `specs/memory/24aa02uid.md`

2 Kbit (256-byte) I²C EEPROM with a factory-programmed, globally unique 32-bit serial number in the permanently write-protected upper half of the address space. The lower 128 bytes are general-purpose read/write EEPROM. Supports byte writes and 8-byte page writes with a 5 ms maximum write cycle, ACK-polling for completion detection, and operates from 1.7 V to 5.5 V at up to 400 kHz. Ideal when you need both a small non-volatile configuration store and a guaranteed unique device identity.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Capacity | 2 Kbit (256 bytes) |
| User EEPROM | 128 bytes (0x00–0x7F) |
| Write-protected block | 128 bytes (0x80–0xFF) |
| Page size | 8 bytes |
| Write cycle time | 5 ms max (3 ms typical) |
| Endurance | > 1 million write cycles |
| Data retention | > 200 years |
| Supply voltage | 1.7 V – 5.5 V |
| Max I²C clock | 400 kHz (Vcc ≥ 2.5 V) / 100 kHz (Vcc < 2.5 V) |
| Unique serial number | 32-bit, factory programmed |

## Address table

The 24AA02UID has no address pins; its I²C address is fixed.

| Pins | Address |
|------|---------|
| A0, A1, A2 not connected | `0x50` |

## Memory map

| Address | Name | Access | Description |
|---------|------|--------|-------------|
| `0x00`–`0x7F` | USER_EEPROM | R/W | 128 bytes of application EEPROM |
| `0x80`–`0xF9` | RESERVED | R | Write-protected, reserved |
| `0xFA` | MFR_CODE | R | Manufacturer code (`0x29` = Microchip) |
| `0xFB` | DEV_CODE | R | Device code (`0x41` = I²C, 2 Kbit) |
| `0xFC`–`0xFF` | SERIAL_NUMBER | R | 32-bit unique serial number, MSB first |

## Quick start

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.memory._24aa02uid import EEPROM24AA02UIDMinimal

connection = I2CConnection(0x50)
eeprom = EEPROM24AA02UIDMinimal(connection)
uid = eeprom.read_uid()
print(uid.hex())               # e.g. 'a1b2c3d4'
eeprom.write_byte(0x00, 0x42)
print(eeprom.read_byte(0x00))  # 66
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "24AA02UID.h"

I2CConnection connection(Wire, 0x50);
EEPROM24AA02UIDMinimal eeprom(connection);

Wire.begin();
uint8_t uid[4];
eeprom.read_uid(uid);
eeprom.write_byte(0x00, 0x42);
Serial.println(eeprom.read_byte(0x00));
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::memory::Eeprom24Aa02UidMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut chip = Eeprom24Aa02UidMinimal::new(dev, 0x50);
let uid = chip.read_uid().unwrap();
println!("{}", hex::encode(uid));
chip.write_byte(0x00, 0x42).unwrap();
println!("{}", chip.read_byte(0x00).unwrap());
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x50, nil, nil)
eeprom, _ := memory.NewEEPROM24AA02UIDMinimal(connection)
uid, _ := eeprom.ReadUID()
fmt.Printf("%02X%02X%02X%02X\n", uid[0], uid[1], uid[2], uid[3])
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.memory.Eeprom24Aa02UidMinimal;

try (var connection = new I2CConnection(1, 0x50)) {
    var eeprom = new Eeprom24Aa02UidMinimal(connection);
    byte[] uid = eeprom.readUid();
    for (byte b : uid) System.out.printf("%02X", b);
    System.out.println();
}
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { EEPROM24AA02UIDMinimal } = require('periph/src/chips/memory/_24aa02uid');

const connection = new I2CConnection(1, 0x50);
const eeprom = new EEPROM24AA02UIDMinimal(connection);

(async () => {
    const uid = await eeprom.readUid();
    console.log(uid.toString('hex'));
    await connection.close();
})();
```

## Sigrok decoder

Decoder `24aa02uid` (`sigrok/24aa02uid/`) stacks on the `i2c` decoder and recognizes addresses `0x50`–`0x57` (the 24xx EEPROM address block; this device is hardwired to `0x50`). See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `mem-write` | Byte/page write, with the target memory address |
| Data | `mem-read` | Byte/sequential read, with the source memory address |
| Data | `ptr-write` | Address pointer set (write with no following data) |
| Warnings | `warning` | Unexpected address/length; reads at `0xFA`/`0xFB` are also flagged if the manufacturer/device code doesn't match `0x29`/`0x41` |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
