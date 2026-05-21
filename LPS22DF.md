# LPS22DF — MEMS barometric pressure + temperature

**Manufacturer:** STMicroelectronics  
**Category:** `pressure`  
**Transports:** I²C, SPI  
**Datasheet:** `datasheets/pressure/lps22df.pdf`  
**Spec:** `specs/pressure/lps22df.md`

Low-power, high-precision piezoresistive absolute pressure sensor. 260–1260 hPa absolute range, 24-bit output with factory calibration, integrated temperature sensor, and embedded 128-sample FIFO. No user calibration step required. Supports I²C (up to 1 MHz), SPI (up to 10 MHz), and MIPI I3C. Typical applications: altimeters, barometers, GPS receivers, drones, weather stations.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Pressure range | 260–1260 hPa (26 000–126 000 Pa) |
| Pressure resolution | 1/4096 hPa ≈ 0.244 Pa |
| Pressure accuracy | ±0.2 hPa (660–1260 hPa, −20 to +65 °C) |
| Temperature range | −40 to +85 °C |
| Temperature resolution | 0.01 °C |
| ODR | 1, 4, 10, 25, 50, 75, 100, 200 Hz; one-shot |
| I²C addresses | `0x5C` (SA0=0) / `0x5D` (SA0=1) |
| Supply voltage | 1.7–3.6 V |
| Supply current | 1.7 µA @ 1 Hz / AVG=4 |
| Package | HLGA-10L, 2.0 × 2.0 × 0.73 mm |

## ODR and averaging

| ODR[3:0] | Rate | AVG[2:0] | Samples |
|----------|------|----------|---------|
| `0000` | Power-down / one-shot | `000` | 4 |
| `0001` | 1 Hz | `001` | 8 |
| `0010` | 4 Hz | `010` | 16 |
| `0011` | 10 Hz | `011` | 32 |
| `0100` | 25 Hz | `100` | 64 |
| `0101` | 50 Hz | `101` | 128 |
| `0110` | 75 Hz | `111` | 512 |
| `0111` | 100 Hz | | |
| `1xxx` | 200 Hz | | |

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.pressure.lps22df import Lps22dfMinimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
transport = I2CTransport(i2c, 0x5C)
sensor = Lps22dfMinimal(transport)
print(sensor.pressure(), "Pa")
print(sensor.temperature(), "°C")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CTransport.h"
#include "LPS22DF.h"

Wire.begin(8, 9, 400000);
I2CTransport transport(Wire, 0x5C);
Lps22dfMinimal sensor(transport);
sensor.begin();
Serial.println(sensor.pressure());
Serial.println(sensor.temperature());
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::pressure::Lps22dfMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut sensor = Lps22dfMinimal::new(dev, 0x5C).unwrap();
println!("{} Pa", sensor.pressure().unwrap());
println!("{} °C", sensor.temperature().unwrap());
```

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | JVM |
|:------:|:---:|:-------:|:--------:|:----:|:---:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
