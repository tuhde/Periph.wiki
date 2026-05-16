# BMP180 — Barometric pressure + temperature

**Manufacturer:** Bosch Sensortec  
**Category:** `pressure`  
**Transports:** I²C  
**Datasheet:** `datasheets/pressure/bmp180.pdf`  
**Spec:** `specs/pressure/bmp180.md`

Piezo-resistive pressure sensor, 300–1100 hPa range. Four oversampling modes (ultra-low-power to ultra-high-resolution). 11 factory-calibrated coefficients must be read at startup for temperature and pressure compensation. Successor to BMP085.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Pressure range | 300–1100 hPa |
| Resolution | 0.01 hPa |
| I²C address | `0x77` (fixed) |
| Supply voltage | 1.62–3.6 V |
| Current draw | 3–32 µA at 1 sample/s |
| Startup time | 10 ms |

## Oversampling modes

| Mode | OSS | Conversion time | RMS noise |
|------|-----|-----------------|-----------|
| Ultra-low-power | 0 | 4.5 ms | 6 Pa |
| Standard | 1 | 7.5 ms | 5 Pa |
| High-resolution | 2 | 13.5 ms | 4 Pa |
| Ultra-high-resolution | 3 | 25.5 ms | 3 Pa |

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.pressure.bmp180 import Bmp180Minimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
transport = I2CTransport(i2c, 0x77)
sensor = Bmp180Minimal(transport)
print(sensor.pressure(), "Pa")
print(sensor.temperature(), "°C")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CTransport.h"
#include "Bmp180.h"

Wire.begin(8, 9, 400000);
I2CTransport transport(Wire, 0x77);
Bmp180Minimal sensor(transport);
sensor.begin();
Serial.println(sensor.pressure());
Serial.println(sensor.temperature());
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::pressure::Bmp180Minimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut sensor = Bmp180Minimal::new(dev, 0x77).unwrap();
println!("{} Pa", sensor.pressure().unwrap());
println!("{} °C", sensor.temperature().unwrap());
```

## Platform support

| Python | C++ | Node.js | Node-RED | Rust |
|:------:|:---:|:-------:|:--------:|:----:|
| ✓ | ✓ | ✓ | ✓ | ✓ |
