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

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.memory.24aa02uid import Chip24AA02UIDMinimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
transport = I2CTransport(i2c, 0x50)
chip = Chip24AA02UIDMinimal(transport)
uid = chip.read_uid()
print(uid.hex())              # e.g. 'a1b2c3d4'
chip.write_byte(0x00, 0x42)
print(chip.read_byte(0x00))  # 66
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CTransport.h"
#include "24aa02uid.h"

Wire.begin(8, 9, 400000);
I2CTransport transport(Wire, 0x50);
Chip24AA02UIDMinimal chip(transport);
chip.begin();
auto uid = chip.readUid();   // returns std::array<uint8_t, 4>
chip.writeByte(0x00, 0x42);
Serial.println(chip.readByte(0x00));
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::memory::Chip24AA02UIDMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut chip = Chip24AA02UIDMinimal::new(dev, 0x50).unwrap();
let uid = chip.read_uid().unwrap();
println!("{}", hex::encode(uid));
chip.write_byte(0x00, 0x42).unwrap();
println!("{}", chip.read_byte(0x00).unwrap());
```

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:---:|:------:|
| | | | | | | |
