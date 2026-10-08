# LPS28DFW — Dual full-scale digital barometer

**Manufacturer:** STMicroelectronics  
**Category:** `pressure`  
**Transports:** I²C  
**Datasheet:** `datasheets/pressure/lps28dfw.pdf`  
**Spec:** `specs/pressure/lps28dfw.md`

Ultra-compact, dual full-scale, absolute digital barometer in a water-resistant CCLGA-7L package. Measures absolute pressure in two selectable full-scale ranges: Mode 1 (260–1260 hPa, ±0.5 hPa accuracy) and Mode 2 (260–4060 hPa, suited for water depth up to 30 m). Temperature is read back as a by-product. Factory-trimmed calibration coefficients are loaded automatically at power-up — no host compensation required. Configurable averaging (4–512 samples), an optional IIR low-pass filter, and a 128-sample FIFO support both high-precision weather logging and very-low-power wearable applications. Typical current consumption is 1.7 µA at 1 Hz with AVG=4.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Pressure range (Mode 1) | 260–1260 hPa, 4096 LSB/hPa |
| Pressure range (Mode 2) | 260–4060 hPa, 2048 LSB/hPa |
| Pressure accuracy | ±0.5 hPa typical |
| Temperature range | −40 to +85 °C, 0.01 °C LSB |
| I²C address | `0x5C` (SA0 = GND, default) or `0x5D` (SA0 = VDD) |
| I²C max clock | 1 MHz (fast mode+); 400 kHz (fast mode) |
| Supply current (1 Hz, AVG=4) | 1.7 µA |
| FIFO depth | 128 samples |
| WHO_AM_I | `0xB4` |
| Package | CCLGA-7L (water-resistant) |

## Averaging and ODR

| `avg` | Samples |
|-------|---------|
| `0` | 4 |
| `1` | 8 |
| `2` | 16 (default) |
| `3` | 32 |
| `4` | 64 |
| `5` | 128 |
| `7` | 512 |

| `odr` | Rate |
|-------|------|
| `0` | Power-down / one-shot |
| `1` | 1 Hz |
| `2` | 4 Hz |
| `3` | 10 Hz |
| `4` | 25 Hz (default) |
| `5` | 50 Hz |
| `6` | 75 Hz |
| `7` | 100 Hz |
| `8` | 200 Hz |

Default (Minimal): Mode 1, AVG=16, ODR=25 Hz, BDU=1, IIR filter enabled.

## Quick start

**Python (MicroPython/CircuitPython/Linux)**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.pressure.lps28dfw import LPS28DFWMinimal

connection = I2CConnection(0x5C)
lps = LPS28DFWMinimal(connection)
print(lps.read_temperature(), "°C")
print(lps.read_pressure(), "hPa")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "LPS28DFW.h"

Wire.begin(SDA, SCL, 400000);
I2CConnection connection(Wire, 0x5C);
LPS28DFWMinimal lps(connection);
Serial.println(lps.read_temperature());
Serial.println(lps.read_pressure());
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::pressure::Lps28dfwMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut lps = Lps28dfwMinimal::new(dev, 0x5C).unwrap();
println!("{} °C", lps.read_temperature().unwrap());
println!("{} hPa", lps.read_pressure().unwrap());
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x5C, nil, nil)
chip, _ := pressure.NewLPS28DFWMinimal(connection)
p, _ := chip.ReadPressure()
t, _ := chip.ReadTemperature()
fmt.Printf("%.1f hPa  %.1f °C\n", p, t)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.pressure.Lps28dfwMinimal;

var connection = new I2CConnection(1, 0x5C);
var lps = new Lps28dfwMinimal(connection);
System.out.println(lps.readTemperature());
System.out.println(lps.readPressure());
connection.close();
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { LPS28DFWMinimal } = require('periph/src/chips/pressure/lps28dfw');

const connection = new I2CConnection(1, 0x5C);
const lps = new LPS28DFWMinimal(connection);

(async () => {
    console.log(await lps.readTemperature(), '°C');
    console.log(await lps.readPressure(), 'hPa');
    await connection.close();
})();
```

## Sigrok decoder

Decoder `lps28dfw` (`sigrok/lps28dfw/`) stacks on the `i2c` decoder. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `ptr-write` | Register pointer written before a data phase |
| Data | `reg-write` | Register byte written |
| Data | `reg-read` | Register byte read |
| Data | `data-read` | Data read |
| Warnings | `warning` | Unexpected read/write length or unrecognized register |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

C++ additionally supports Arduino, Linux GCC, Zephyr RTOS, ESP-IDF, Raspberry Pi Pico SDK, and STM32Cube (NUCLEO-F411RE). Rust additionally supports ESP32-S3 bare-metal (esp-hal). Go additionally supports TinyGo (Raspberry Pi Pico W). A sigrok protocol decoder is available at `sigrok/lps28dfw/`. UIFlow 1 (`.m5b`) blocks are available for MicroPython on M5Stack; the UIFlow 2 (`.m5b2`) block is a placeholder pending a real export from the Block Designer (see `python/uiflow2/UIFLOW2_BLOCKS.md`).

## See also

- [LPS33HW](LPS33HW.md) — sibling water-resistant pressure sensor, single full-scale range
- [BMP384](BMP384.md) — alternative high-precision pressure sensor with SPI support
