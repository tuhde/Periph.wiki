# ADXL345

**Manufacturer:** Analog Devices  
**Category:** Accelerometer  
**Transports:** I²C, SPI  
**Datasheet:** `datasheets/accelerometer/adxl345.pdf`  
**Spec:** `specs/accelerometer/adxl345.md`

## Overview

The ADXL345 is a small, ultralow-power, 3-axis MEMS accelerometer with 13-bit resolution at up to ±16 *g*. A full-resolution mode keeps a constant 3.9 mg/LSB scale factor across all measurement ranges. Built-in motion detection (single/double tap, activity/inactivity, free-fall), a 32-level FIFO, and two configurable interrupt outputs (INT1/INT2) make it suitable for motion-triggered logging, tilt sensing, and gesture detection.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Measurement ranges | ±2, ±4, ±8, ±16 g |
| Resolution | 13-bit (3.9 mg/LSB, full-resolution mode) |
| Output data rate | 6.25 Hz – 3200 Hz |
| FIFO | 32 levels; bypass, FIFO, stream, trigger modes |
| Supply voltage | 2.0–3.6 V |
| I²C max clock | 400 kHz |
| SPI max clock | 5 MHz |
| SPI mode | Mode 3 (CPOL=1, CPHA=1), MSB first, CS active low |
| DEVID | `0xE5` |

## I²C Addresses

| SDO/ALT ADDRESS pin | Address |
|----------------------|---------|
| GND (default) | `0x53` |
| VDDIO | `0x1D` |

## Minimal vs Full

- **Minimal** — full-resolution mode, ±2 g range, 100 Hz ODR, normal power, FIFO bypass, no offsets. `read()` only.
- **Full** — adds range/ODR/low-power selection, per-axis offset calibration, single/double-tap detection, activity/inactivity detection, free-fall detection, FIFO configuration and draining, interrupt routing, sleep/auto-sleep/link mode, and self-test.

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.accelerometer.adxl345 import ADXL345Minimal

i2c = I2C(0, sda=Pin(21), scl=Pin(22), freq=400_000)
connection = I2CConnection(i2c, 0x53)
accel = ADXL345Minimal(connection)
x, y, z = accel.read()
print(f"x={x:.3f} y={y:.3f} z={z:.3f} g")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnectionArduino.h"
#include "ADXL345.h"

I2CConnectionArduino connection(Wire, 0x53);
ADXL345Minimal accel(connection);

void setup() {
    Wire.begin(21, 22, 400000);
}
void loop() {
    float x, y, z;
    accel.read(x, y, z);
    Serial.printf("x=%.3f y=%.3f z=%.3f g\n", x, y, z);
    delay(100);
}
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::accelerometer::Adxl345Minimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut accel = Adxl345Minimal::new(dev, 0x53, false).unwrap();
let (x, y, z) = accel.read().unwrap();
println!("x={:.3} y={:.3} z={:.3} g", x, y, z);
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x53, nil, nil)
accel, _ := accelerometer.NewADXL345Minimal(connection, false)
x, y, z, _ := accel.Read()
fmt.Printf("x=%.3f y=%.3f z=%.3f g\n", x, y, z)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.accelerometer.Adxl345Minimal;

try (var connection = new I2CConnection(1, 0x53)) {
    var accel = new Adxl345Minimal(connection);
    double[] xyz = accel.read();
    System.out.printf("x=%.3f y=%.3f z=%.3f g%n", xyz[0], xyz[1], xyz[2]);
}
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { ADXL345Minimal } = require('periph/src/chips/accelerometer/adxl345');

const connection = new I2CConnection(1, 0x53);
const accel = new ADXL345Minimal(connection);

(async () => {
    const [x, y, z] = await accel.read();
    console.log(`x=${x.toFixed(3)} y=${y.toFixed(3)} z=${z.toFixed(3)} g`);
    await connection.close();
})();
```

## Sigrok decoder

Decoder `adxl345` (`sigrok/adxl345/`) stacks on the `i2c` decoder and recognizes addresses `0x53`, `0x1D`. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
