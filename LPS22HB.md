# LPS22HB — MEMS Nano Pressure Sensor

**Manufacturer:** STMicroelectronics  
**Category:** `pressure`  
**Transports:** I²C, SPI  
**Datasheet:** `datasheets/pressure/lps22hb.pdf`  
**Spec:** `specs/pressure/lps22hb.md`

Ultra-compact piezoresistive absolute pressure sensor (260–1260 hPa) with 24-bit pressure and 16-bit temperature output, ODR 1–75 Hz, one-shot mode, 32-slot FIFO, data-ready/FIFO/threshold interrupts. **Register-identical to the [[LPS33HW]]** (same `WHO_AM_I` = `0xB1`).

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C addresses | `0x5C` / `0x5D` (SA0) |
| Bus | I²C ≤ 400 kHz, SPI ≤ 10 MHz |
| Pressure | 260–1260 hPa, 4096 LSB/hPa |
| Temperature | 100 LSB/°C |
| Supply | 1.7–3.6 V; 12 µA at 1 Hz, 3 µA low-current, 1 µA power-down |
| Identity | `WHO_AM_I` (`0x0F`) = `0xB1` (shared with LPS33HW) |

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.pressure.lps22hb import Lps22hbMinimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
connection = I2CConnection(i2c, 0x5C)
sensor = Lps22hbMinimal(connection)
print(sensor.pressure(), "Pa")
print(sensor.temperature(), "°C")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "Lps22hb.h"

Wire.begin(8, 9, 400000);
I2CConnection connection(Wire, 0x5C);
Lps22hbMinimal sensor(connection);
sensor.begin();
Serial.println(sensor.pressure());
Serial.println(sensor.temperature());
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::pressure::Lps22hbMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut sensor = Lps22hbMinimal::new(dev, 0x5C).unwrap();
println!("{} Pa", sensor.pressure().unwrap());
println!("{} °C", sensor.temperature().unwrap());
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x5C, nil, nil)
sensor, _ := pressure.NewLPS22HBMinimal(connection, 0x5C)
t, _ := sensor.Temperature()
p, _ := sensor.Pressure()
fmt.Printf("T=%.2f C  P=%.1f Pa\n", t, p)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.pressure.Lps22hbMinimal;

var connection = new I2CConnection(1, 0x5C);
var sensor = new Lps22hbMinimal(connection);
System.out.println(sensor.temperature());
System.out.println(sensor.pressure());
connection.close();
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { LPS22HBMinimal } = require('periph/src/chips/pressure/lps22hb');

const connection = new I2CConnection(1, 0x5C);
const lps = new LPS22HBMinimal(connection);

(async () => {
    console.log(await lps.temperature(), '°C');
    console.log(await lps.pressure(), 'Pa');
    await connection.close();
})();
```

## Sigrok decoder

Decoder `lps22hb` (`sigrok/lps22hb/`) stacks on the `i2c` decoder and annotates every register access (data, status, warnings). See [[Sigrok]]. No timing annotation pair is emitted (the datasheet states no checkable timing).

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
