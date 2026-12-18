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

| ODR[3:0] | Rate |
|----------|------|
| `0000` | Power-down / one-shot |
| `0001` | 1 Hz |
| `0010` | 4 Hz |
| `0011` | 10 Hz |
| `0100` | 25 Hz |
| `0101` | 50 Hz |
| `0110` | 75 Hz |
| `0111` | 100 Hz |
| `1xxx` | 200 Hz |

| AVG[2:0] | Samples averaged |
|----------|-------------------|
| `000` | 4 |
| `001` | 8 |
| `010` | 16 |
| `011` | 32 |
| `100` | 64 |
| `101` | 128 |
| `111` | 512 |

## Quick start

**Python (MicroPython/CircuitPython/Linux)**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.pressure.lps22df import LPS22DFMinimal

connection = I2CConnection(0x5C)
lps = LPS22DFMinimal(connection)
print(lps.pressure(), "Pa")
print(lps.temperature(), "°C")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "LPS22DF.h"

Wire.begin(SDA, SCL, 400000);
I2CConnection connection(Wire, 0x5C);
LPS22DFMinimal lps(connection);
Serial.println(lps.pressure());
Serial.println(lps.temperature());
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::pressure::Lps22dfMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut lps = Lps22dfMinimal::new(dev, 0x5C, false).unwrap();
println!("{} Pa", lps.pressure().unwrap());
println!("{} °C", lps.temperature().unwrap());
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x5C, nil, nil)
chip, _ := pressure.NewLPS22DFMinimal(connection, false)
p, _ := chip.Pressure()
t, _ := chip.Temperature()
fmt.Printf("%.2f Pa  %.2f °C\n", p, t)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.pressure.Lps22dfMinimal;

var connection = new I2CConnection(1, 0x5C);
var lps = new Lps22dfMinimal(connection);
System.out.println(lps.pressure());
System.out.println(lps.temperature());
connection.close();
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { LPS22DFMinimal } = require('periph/src/chips/pressure/lps22df');

const connection = new I2CConnection(1, 0x5C);
const lps = new LPS22DFMinimal(connection);

(async () => {
    console.log(await lps.pressure(), 'Pa');
    console.log(await lps.temperature(), '°C');
    await connection.close();
})();
```

## Timeouts

Waiting for a new sample is bounded to about 2 s (2000 polls, 1 ms apart). After that the driver reports a timeout: an exception or error, or in C++ NaN from `pressure()` / `temperature()` and `false` from `oneshot()`.

## Sigrok decoder

Decoder `lps22df` (`sigrok/lps22df/`) stacks on the `i2c` decoder. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `reg-write` | Register byte written |
| Data | `reg-read` | Register byte read |
| Data | `press-read` | Pressure burst read |
| Data | `temp-read` | Temperature burst read |
| Data | `fifo-count` | FIFO sample count read |
| Data | `fifo-read` | FIFO pressure burst read |
| Warnings | `warning` | Unexpected read/write length or unrecognized register |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
