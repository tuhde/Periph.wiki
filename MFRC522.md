# MFRC522 — MIFARE and NTAG Frontend

**Manufacturer:** NXP Semiconductors
**Category:** `rfid`
**Transports:** SPI, I²C, UART
**Datasheet:** `datasheets/rfid/mfrc522.pdf`
**Spec:** `specs/rfid/mfrc522.md`

Highly integrated 13.56 MHz contactless reader/writer IC supporting ISO/IEC 14443 A, MIFARE Classic (Mini/1K/4K) with Crypto1 authentication, MIFARE Ultralight, and NTAG. Drives a reader antenna directly, handles framing/parity/CRC in hardware via an internal contactless UART, and buffers commands through a 64-byte FIFO. Transfer speeds up to 848 kBd. The most widely used chip for building card readers — access control, ticketing, asset tracking.

## Key parameters

| Parameter | Value |
|-----------|-------|
| RF carrier | 13.56 MHz |
| Protocol | ISO/IEC 14443 A, MIFARE Classic/Ultralight, NTAG |
| Transfer speeds | 106, 212, 424, 848 kBd |
| Typical read range | up to 50 mm (antenna/tuning dependent) |
| FIFO | 64 bytes |
| Supply voltage | 2.5–3.6 V |
| Package | HVQFN32, 5×5×0.85 mm |
| SPI clock | up to 10 Mbit/s |
| I²C clock | up to 400 kHz (Fast mode), up to 3.4 Mbit/s (High-speed mode) |
| UART baud | 7.2 kBd–1228.8 kBd (default 9.6 kBd) |
| Default I²C address | `0x28` (pin `EA` = LOW, address pins tied LOW) |

## Address / mode table

| Pin `EA` | Address source | Range |
|----------|----------------|-------|
| LOW | Upper 4 bits fixed `0101b`, lower 3 bits from `ADR_0`–`ADR_2` pins | `0x28`–`0x2F` |
| HIGH | Fully custom via `ADR_0`–`ADR_5` pins (`ADR_6` fixed 0) | `0x00`–`0x3F` |

Host interface (SPI/I²C/UART) is auto-detected from pin wiring at power-on/reset — it is not selected in software.

## Quick start

**Python (Linux — SPI)**
```python
from periph.connection.spi_linux import SPIConnection
from periph.chips.rfid.mfrc522 import Mfrc522Minimal

connection = SPIConnection(bus_num=0, device_num=0, mode=0, max_speed_hz=1_000_000)
reader = Mfrc522Minimal(connection)
while True:
    uid = reader.read_uid()
    if uid:
        print("Card UID:", uid.hex())
```

**C++ (Arduino — SPI)**
```cpp
#include <SPI.h>
#include "SPIConnection.h"
#include "MFRC522.h"

SPIConnection connection(SPI, 10, SPISettings(1000000, MSBFIRST, SPI_MODE0));
MFRC522Minimal reader(connection);

void setup() {
    SPI.begin();
    reader.begin();
}
void loop() {
    uint8_t uid[10];
    int len = reader.readUid(uid);
    if (len > 0) {
        Serial.println("Card detected");
    }
}
```

**Rust (Linux — SPI)**
```rust
use linux_embedded_hal::SpidevDevice;
use periph::chips::rfid::Mfrc522Minimal;

let spi = SpidevDevice::open("/dev/spidev0.0").unwrap();
let mut reader = Mfrc522Minimal::new(spi).unwrap();
if let Some(uid) = reader.read_uid().unwrap() {
    println!("Card UID: {:02X?}", uid);
}
```

**Go (Linux — I²C)**
```go
connection, _ := connection.NewI2CConnection(1, 0x28, nil, nil)
reader, _ := rfid.NewMFRC522Minimal(connection)
present, _ := reader.IsCardPresent()
if present {
    uid, _ := reader.ReadUID()
    fmt.Printf("Card UID: %X\n", uid)
}
```

**JVM (Java — I²C)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.rfid.Mfrc522Minimal;

var connection = new I2CConnection(1, 0x28);
var reader = new Mfrc522Minimal(connection, Mfrc522Minimal.BUS_I2C);
boolean present = reader.isCardPresent();
if (present) {
    byte[] uid = reader.readUid();
    System.out.println("Card UID: " + java.util.Arrays.toString(uid));
}
connection.close();
```

**Node.js (SPI)**
```js
const { SPIConnection } = require('periph/src/connection/spi');
const { MFRC522Minimal } = require('periph/src/chips/rfid/mfrc522');

const connection = new SPIConnection(0, 0, { maxSpeedHz: 1_000_000, mode: 0 });
const reader = new MFRC522Minimal(connection);

(async () => {
    const present = await reader.isCardPresent();
    if (present) {
        const uid = await reader.readUid();
        console.log('Card UID:', uid ? uid.toString('hex') : null);
    }
    await connection.close();
})();
```

## Sigrok decoder

Decoder `mfrc522` (`sigrok/mfrc522/`) stacks on the `spi` decoder and also decodes ISO/IEC 14443-3 PICC commands carried in FIFO frames. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `reg-write` | Register byte written |
| Data | `reg-read` | Register byte read |
| Data | `cmd-write` | `CommandReg` write (command dispatch) |
| Data | `fifo-frame` | FIFO frame decoded as a PICC command/response |
| Warnings | `warning` | Unexpected read/write length or unrecognized register |
| Timing | `reset-recovery` | Post-reset recovery window |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
