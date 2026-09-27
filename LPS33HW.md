# LPS33HW — Water-resistant MEMS pressure + temperature

**Manufacturer:** STMicroelectronics  
**Category:** `pressure`  
**Transports:** I²C, SPI  
**Datasheet:** `datasheets/pressure/lps33hw.pdf`  
**Spec:** `specs/pressure/lps33hw.md`

Water-resistant piezoresistive MEMS absolute pressure and temperature sensor in a hermetically sealed CCLGA-10L package (3.3 × 3.3 × 2.9 mm) rated IPx8. 260–1260 hPa pressure range, 24-bit factory-calibrated output, 16-bit temperature output. No user calibration required. Embedded 32-slot FIFO buffers pressure and temperature pairs. ODR 1–75 Hz or one-shot. I²C addresses 0x5C/0x5D; SPI up to 10 MHz. Typical applications: drones, wearables, outdoor weather stations, and any application exposed to water or moisture.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Pressure range | 260–1260 hPa (26 000–126 000 Pa) |
| Pressure resolution | 1/4096 hPa ≈ 0.244 Pa |
| Pressure accuracy | ±0.1 hPa (800–1100 hPa, 0–+65 °C) |
| Temperature range | −40 to +85 °C |
| Temperature resolution | 0.01 °C |
| ODR | 1, 10, 25, 50, 75 Hz; one-shot |
| I²C addresses | `0x5C` (SA0=0) / `0x5D` (SA0=1) |
| I²C max clock | 400 kHz |
| SPI max clock | 10 MHz |
| Supply voltage | 1.7–3.6 V |
| Supply current (1 Hz, normal) | 15 µA |
| Supply current (1 Hz, LC_EN=1) | 3 µA |
| Supply current (power-down) | 1 µA |
| FIFO depth | 32 slots (pressure + temperature per slot) |
| WHO_AM_I | `0xB1` |
| Package | CCLGA-10L, 3.3 × 3.3 × 2.9 mm (IPx8) |

## ODR selection

| ODR[2:0] | Rate |
|----------|------|
| `000` | Power-down / one-shot |
| `001` | 1 Hz |
| `010` | 10 Hz |
| `011` | 25 Hz |
| `100` | 50 Hz |
| `101` | 75 Hz |

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.pressure.lps33hw import Lps33hwMinimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
connection = I2CConnection(i2c, 0x5C)
sensor = Lps33hwMinimal(connection)
print(sensor.pressure(), "Pa")
print(sensor.temperature(), "°C")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "Lps33hw.h"

Wire.begin(8, 9, 400000);
I2CConnection connection(Wire, 0x5C);
Lps33hwMinimal sensor(connection);
sensor.begin();
Serial.println(sensor.pressure());
Serial.println(sensor.temperature());
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::pressure::Lps33hwMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut sensor = Lps33hwMinimal::new(dev, 0x5C).unwrap();
println!("{} Pa", sensor.pressure().unwrap());
println!("{} °C", sensor.temperature().unwrap());
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x5C, nil, nil)
sensor, _ := pressure.NewLPS33HWMinimal(connection, 0x5C)
t, _ := sensor.Temperature()
p, _ := sensor.Pressure()
fmt.Printf("T=%.2f C  P=%.1f Pa\n", t, p)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.pressure.Lps33hwMinimal;

var connection = new I2CConnection(1, 0x5C);
var sensor = new Lps33hwMinimal(connection);
System.out.println(sensor.temperature());
System.out.println(sensor.pressure());
connection.close();
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { LPS33HWMinimal } = require('periph/src/chips/pressure/lps33hw');

const connection = new I2CConnection(1, 0x5C);
const lps = new LPS33HWMinimal(connection);

(async () => {
    console.log(await lps.temperature(), '°C');
    console.log(await lps.pressure(), 'Pa');
    await connection.close();
})();
```

## Sigrok decoder

Decoder `lps33hw` (`sigrok/lps33hw/`) stacks on the `i2c` decoder. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `ptr-write` | Register pointer written before a data phase |
| Data | `reg-write` | Register byte written |
| Data | `reg-read` | Register byte read |
| Data | `burst-read` | Multi-byte burst read |
| Warnings | `warning` | Unexpected read/write length or unrecognized register |
| Timing | `one-shot-start` / `one-shot-done` | One-shot conversion bounds |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
