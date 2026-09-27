# L3GD20H

**Manufacturer:** STMicroelectronics  
**Category:** Gyroscope  
**Transports:** I²C, SPI  
**Datasheet:** `datasheets/gyroscope/l3gd20h.pdf`  
**Spec:** `specs/gyroscope/l3gd20h.md`

## Overview

The L3GD20H is a MEMS 3-axis digital gyroscope that measures angular rate on X, Y, and Z axes. It supports ±250, ±500, and ±2000 dps full-scale ranges with 16-bit output, configurable output data rates (95–760 Hz), a 32-slot FIFO, and hardware interrupt outputs. The L3GD20H is the successor to the L3GD20; both share the same register map and differ only in WHO_AM_I (0xD7 vs 0xD4). Primary use case: orientation sensing, motion detection, and stabilization.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Angular rate ranges | ±250, ±500, ±2000 dps |
| Sensitivity | 8.75 / 17.50 / 70.0 mdps/digit |
| Resolution | 16-bit two's complement |
| Output data rate | 95 / 190 / 380 / 760 Hz |
| FIFO depth | 32 slots |
| Supply voltage | 2.4–3.6 V |
| I²C max clock | 400 kHz |
| SPI max clock | 10 MHz |
| WHO_AM_I | 0xD7 (L3GD20H), 0xD4 (L3GD20) |

## I²C Addresses

| SA0/SDO pin | Address |
|-------------|---------|
| GND | `0x6A` |
| VCC | `0x6B` |

CS must be tied HIGH to select I²C mode.

## SPI Configuration

- Mode 3 (CPOL=1, CPHA=1), 10 MHz max, MSB first
- First byte: `[RW̄][MS̄][AD5..AD0]` — set bit 6 for multi-byte burst

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.gyroscope.l3gd20h import L3gd20hMinimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
connection = I2CConnection(i2c, 0x6A)
gyro = L3gd20hMinimal(connection)
x, y, z = gyro.gyro()
print(f"ω: x={x:.3f} y={y:.3f} z={z:.3f} rad/s")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "L3gd20h.h"

I2CConnection connection(Wire, 0x6A);
L3gd20hMinimal gyro(connection);

void setup() {
    Wire.begin(8, 9, 400000);
    gyro.begin();
}
void loop() {
    auto [x, y, z] = gyro.gyro();
    Serial.printf("ω: x=%.3f y=%.3f z=%.3f rad/s\n", x, y, z);
    delay(100);
}
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::gyroscope::L3gd20hMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut gyro = L3gd20hMinimal::new(dev, 0x6A).unwrap();
let (x, y, z) = gyro.gyro().unwrap();
println!("ω: x={:.3} y={:.3} z={:.3} rad/s", x, y, z);
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x6A, nil, nil)
gyro, _ := gyroscope.NewL3GD20HMinimal(connection, false)
x, y, z, _ := gyro.AngularRate()
fmt.Printf("ω: x=%.3f y=%.3f z=%.3f rad/s\n", x, y, z)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.gyroscope.L3gd20hMinimal;

var connection = new I2CConnection(1, 0x6A);
var gyro = new L3gd20hMinimal(connection);
float[] xyz = gyro.gyro();
System.out.printf("ω: x=%.3f y=%.3f z=%.3f rad/s%n", xyz[0], xyz[1], xyz[2]);
connection.close();
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { L3GD20HMinimal } = require('periph/src/chips/gyroscope/l3gd20h');

const connection = new I2CConnection(1, 0x6A);
const gyro = new L3GD20HMinimal(connection);

(async () => {
    const [x, y, z] = await gyro.gyro();
    console.log(`ω: x=${x.toFixed(3)} y=${y.toFixed(3)} z=${z.toFixed(3)} rad/s`);
    await connection.close();
})();
```

## Sigrok decoder

Decoder `l3gd20h` (`sigrok/l3gd20h/`) stacks on the `i2c` or `spi` decoder, whichever transport is wired. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `ptr-write` | Register pointer written before a data phase |
| Data | `reg-write` | Register byte written |
| Data | `reg-read` | Register byte read |
| Warnings | `warning` | Unexpected read/write length or unrecognized register |
| Timing | `poweron-start` | `CTRL_REG1` write with PD=1 (power-up) |
| Timing | `poweron-ready` | First register read after power-on |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## L3GD20H vs L3GD20

| Feature | L3GD20H | L3GD20 |
|---------|---------|--------|
| WHO_AM_I | `0xD7` | `0xD4` |
| Register map | Identical | — |
| Driver support | Both accepted | — |
