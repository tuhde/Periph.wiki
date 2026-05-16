# INA226 — 36V power monitor (16-bit)

**Manufacturer:** Texas Instruments  
**Category:** `power`  
**Transports:** I²C, SMBus  
**Datasheet:** `datasheets/power/ina226.pdf`  
**Spec:** `specs/power/ina226.md`

16-bit shunt and bus voltage monitor, 36 V max. Hardware averaging (1–1024 samples), programmable conversion times, and a flexible alert engine (over/under threshold on shunt voltage, bus voltage, current, or power). Newer, higher-resolution sibling of the INA219.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Bus voltage range | 0–36 V |
| Shunt voltage range | ±81.92 mV (2.5 µV LSB) |
| Bus voltage resolution | 1.25 mV LSB |
| Hardware averaging | 1, 4, 16, 64, 128, 256, 512, 1024 samples |
| I²C addresses | `0x40`–`0x4F` (A0, A1 pins) |
| Supply voltage | 2.7–5.5 V |
| Max I²C clock | 400 kHz (fast mode), 2.94 MHz (high-speed) |

## Address table

| A1 | A0 | Address |
|----|----|---------|
| GND | GND | `0x40` |
| GND | VS | `0x41` |
| GND | SDA | `0x42` |
| GND | SCL | `0x43` |
| VS | GND | `0x44` |
| VS | VS | `0x45` |
| VS | SDA | `0x46` |
| VS | SCL | `0x47` |
| SDA | GND | `0x48` |
| SDA | VS | `0x49` |
| SDA | SDA | `0x4A` |
| SDA | SCL | `0x4B` |
| SCL | GND | `0x4C` |
| SCL | VS | `0x4D` |
| SCL | SDA | `0x4E` |
| SCL | SCL | `0x4F` |

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.power.ina226 import Ina226Minimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
transport = I2CTransport(i2c, 0x40)
sensor = Ina226Minimal(transport, shunt_ohms=0.1, max_amps=2.0)
print(sensor.voltage(), "V")
print(sensor.current(), "A")
print(sensor.power(), "W")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CTransport.h"
#include "Ina226.h"

Wire.begin(8, 9, 400000);
I2CTransport transport(Wire, 0x40);
Ina226Minimal sensor(transport, 0.1f, 2.0f);
sensor.begin();
Serial.println(sensor.voltage());
Serial.println(sensor.current());
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::power::Ina226Minimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut sensor = Ina226Minimal::new(dev, 0x40, 0.1, 2.0).unwrap();
println!("{} V", sensor.voltage().unwrap());
println!("{} A", sensor.current().unwrap());
```

## Platform support

| Python | C++ | Node.js | Node-RED | Rust |
|:------:|:---:|:-------:|:--------:|:----:|
| ✓ | ✓ | ✓ | ✓ | ✓ |
