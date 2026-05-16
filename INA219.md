# INA219 — 26V power monitor (12-bit)

**Manufacturer:** Texas Instruments  
**Category:** `power`  
**Transports:** I²C, SMBus  
**Datasheet:** `datasheets/power/ina219.pdf`  
**Spec:** `specs/power/ina219.md`

12-bit shunt and bus voltage monitor. Selectable PGA gain (÷1/÷2/÷4/÷8 → ±40/±80/±160/±320 mV full-scale) and bus range (16 V / 32 V). Calibration register converts shunt voltage to current in hardware. Older, lower-resolution sibling of the INA226 — same address scheme and calibration model but different register layout and no hardware averaging.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Bus voltage range | 0–26 V (16 V or 32 V mode) |
| Shunt voltage range | ±40 mV to ±320 mV (PGA-dependent) |
| ADC resolution | 12-bit |
| I²C addresses | `0x40`–`0x4F` (A0, A1 pins) |
| Supply voltage | 3–5.5 V |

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
from periph.chips.power.ina219 import Ina219Minimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
transport = I2CTransport(i2c, 0x40)
sensor = Ina219Minimal(transport, shunt_ohms=0.1, max_amps=2.0)
print(sensor.voltage(), "V")
print(sensor.current(), "A")
print(sensor.power(), "W")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CTransport.h"
#include "Ina219.h"

Wire.begin(8, 9, 400000);
I2CTransport transport(Wire, 0x40);
Ina219Minimal sensor(transport, 0.1f, 2.0f);
sensor.begin();
Serial.println(sensor.voltage());
Serial.println(sensor.current());
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::power::Ina219Minimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut sensor = Ina219Minimal::new(dev, 0x40, 0.1, 2.0).unwrap();
println!("{} V", sensor.voltage().unwrap());
println!("{} A", sensor.current().unwrap());
```

## Platform support

| Python | C++ | Node.js | Node-RED | Rust |
|:------:|:---:|:-------:|:--------:|:----:|
| ✓ | ✓ | ✓ | ✓ | ✓ |
