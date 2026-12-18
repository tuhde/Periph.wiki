# AHT21 — Temperature and Humidity Sensor

**Manufacturer:** ASAIR (Guangzhou Aosong Electronics)  
**Category:** `environmental`  
**Transports:** I²C  
**Datasheet:** `datasheets/environmental/aht21.pdf`  
**Spec:** `specs/environmental/aht21.md`

Fully calibrated digital temperature and humidity sensor in a 3×3×0.8 mm SMD package. An on-chip ASIC processes raw MEMS capacitive humidity and temperature elements and outputs calibrated values directly over I²C — no host-side calibration required. Fixed I²C address 0x38, command-based protocol (no register map).

> Measures temperature and humidity only (no pressure). Placed in `environmental` as the closest fit for a combined T+RH sensor.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x38` (fixed) |
| I²C max clock | 400 kHz (Fast mode) |
| Humidity range | 0–100 %RH |
| Humidity resolution | 0.024 %RH |
| Temperature range | −40–120 °C (sensor spec); raw range −50–150 °C |
| Temperature resolution | ~0.01 °C |
| Humidity response time (τ63) | ~8 s at 25 °C, 1 m/s airflow |
| Supply voltage | 2.2–5.5 V |
| Package | 3 × 3 × 0.8 mm |

## Quick start

**Python (Linux)**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.environmental.aht21 import AHT21Minimal

connection = I2CConnection(0x38)
aht = AHT21Minimal(connection)
r = aht.read()
print(r['temperature_c'], r['humidity_pct'])
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "AHT21.h"

I2CConnection connection(Wire, 0x38);
AHT21Minimal aht(connection);

void setup() {
    Wire.begin();
}
void loop() {
    float t, h;
    aht.read(t, h);
    Serial.print(t); Serial.print(" C  "); Serial.print(h); Serial.println(" %RH");
}
```

**Rust**
```rust
use linux_embedded_hal::{I2cdev, Delay};
use periph::chips::environmental::Aht21Minimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut delay = Delay;
let mut chip = Aht21Minimal::new(dev, 0x38, &mut delay).unwrap();
let (t, h) = chip.read(&mut delay).unwrap();
println!("T={:.2} C  H={:.2} %RH", t, h);
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x38, nil, nil)
chip, _ := environmental.NewAHT21Minimal(connection)
t, h, _ := chip.Read()
fmt.Printf("T=%.2f C  H=%.2f %%RH\n", t, h)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.environmental.Aht21Minimal;

try (var connection = new I2CConnection(1, 0x38)) {
    var aht = new Aht21Minimal(connection);
    double[] r = aht.read();
    System.out.printf("T=%.2f °C  H=%.2f %%RH%n", r[0], r[1]);
}
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { AHT21Minimal } = require('periph/src/chips/environmental/aht21');

const connection = new I2CConnection(1, 0x38);
const aht = new AHT21Minimal(connection);

(async () => {
    const r = await aht.read();
    console.log(r.temperature_c, r.humidity_pct);
    await connection.close();
})();
```

## Failed reads

A failed transfer is reported as an exception or error. In C++, `read()` returns `false`; check it before using the values.

## Sigrok decoder

Decoder `aht21` (`sigrok/aht21/`) stacks on the `i2c` decoder and recognizes the fixed address `0x38`. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `cmd-write` | Command byte written (trigger measurement, soft reset, init) |
| Data | `status-read` | Single-byte status read (busy/calibrated flags) |
| Data | `data-read` | 6-byte measurement read, decoded to temperature and humidity |
| Warnings | `warning` | Unexpected read/write length or unrecognized command |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
