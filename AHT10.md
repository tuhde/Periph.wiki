# AHT10 — Temperature and Humidity Sensor

**Manufacturer:** ASAIR (Guangzhou Aosong Electronics)  
**Category:** `environmental`  
**Transports:** I²C  
**Datasheet:** `datasheets/environmental/aht10.pdf`  
**Spec:** `specs/environmental/aht10.md`

Fully calibrated digital temperature and humidity sensor in a 4×5×1.6 mm DFN-6 package; predecessor of the AHT20/AHT21. Calibrated 20-bit values over I²C, command-based protocol (no register map), no CRC.

> Measures temperature and humidity only (no pressure). Supply **1.8–3.6 V** — do not use 5 V.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x38` (some modules offer `0x39` via ADR; unverified) |
| I²C max clock | 400 kHz |
| Humidity | 0–100 %RH, 0.024 %RH resolution, ±2 %RH typ. |
| Temperature | −40–85 °C, 0.01 °C resolution, ±0.3 °C typ. |
| Measurement time | > 75 ms |
| Supply voltage | 1.8–3.6 V |

## Commands

`0xE1 0x08 0x00` init, `0xAC 0x33 0x00` trigger, `0xBA` soft reset; status byte: BUSY (bit 7), MODE (6:5), CAL (bit 3).

## Differences from AHT20/AHT21

Init command `0xE1`, calibration mask `0x08`, 1.8–3.6 V supply, no CRC byte (so no `read_with_crc`; the Full class adds `read_raw`, `read_status`, `dew_point`); frame and formulas are identical.

## Quick start

**Python (Linux)**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.environmental.aht10 import AHT10Minimal

connection = I2CConnection(0x38)
aht = AHT10Minimal(connection)
r = aht.read()
print(r['temperature_c'], r['humidity_pct'])
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "AHT10.h"

I2CConnection connection(Wire, 0x38);
AHT10Minimal aht(connection);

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
use periph::chips::environmental::Aht10Minimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut delay = Delay;
let mut chip = Aht10Minimal::new(dev, 0x38, &mut delay).unwrap();
let (t, h) = chip.read(&mut delay).unwrap();
println!("T={:.2} C  H={:.2} %RH", t, h);
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x38, nil, nil)
chip, _ := environmental.NewAHT10Minimal(connection)
t, h, _ := chip.Read()
fmt.Printf("T=%.2f C  H=%.2f %%RH\n", t, h)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.environmental.Aht10Minimal;

try (var connection = new I2CConnection(1, 0x38)) {
    var aht = new Aht10Minimal(connection);
    double[] r = aht.read();
    System.out.printf("T=%.2f °C  H=%.2f %%RH%n", r[0], r[1]);
}
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { AHT10Minimal } = require('periph/src/chips/environmental/aht10');

const connection = new I2CConnection(1, 0x38);
const aht = new AHT10Minimal(connection);

(async () => {
    const r = await aht.read();
    console.log(r.temperature_c, r.humidity_pct);
    await connection.close();
})();
```

## Failed reads

A failed transfer is reported as an exception or error. In C++, `read()` returns `false`; check it before using the values.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
