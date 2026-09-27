# VL53L0X — Time-of-Flight Laser Ranging Sensor

**Manufacturer:** STMicroelectronics
**Category:** `tof`
**Transports:** I²C
**Datasheet:** `datasheets/tof/vl53l0x.pdf`
**Spec:** `specs/tof/vl53l0x.md`

Time-of-Flight laser-ranging module with a 940 nm Class 1 VCSEL emitter, a SPAD receiving
array and an embedded ranging microcontroller in a 4.4 × 2.4 × 1.0 mm package. Measures
absolute distance up to ~2 m largely independent of target reflectance, with a 25° field
of view. Single-shot, back-to-back continuous, and timed continuous ranging; a configurable
timing budget (20 ms minimum, 33 ms default, 200 ms for high accuracy) trades speed for
accuracy. GPIO1 interrupt (new sample ready or distance thresholds), XSHUT hardware standby,
and a volatile programmable I²C address for multi-sensor buses.

The datasheet has no register map — ST documents the chip only through its C API
(STSW-IMG005 / UM2039). The spec derives registers, the tuning table and the
initialization sequence from that API, as Pololu's VL53L0X library does.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x29` default (datasheet: 8-bit `0x52`); programmable, volatile (resets on power-up/XSHUT) |
| I²C max clock | 400 kHz |
| Range | up to 1.2 m default profile, 2 m+ long-range profile (white target, indoor) |
| Field of view | 25° |
| Timing budget | 20 ms min, 33 ms default, up to 200 ms (high accuracy) |
| Ranging profiles | default, long range, high speed, high accuracy |
| Emitter | 940 nm VCSEL, Class 1 (IEC 60825-1:2014) |
| Supply voltage | 2.6–3.5 V (AVDD) |
| Current | 19 mA avg active ranging, 40 mA peak; 5 µA HW standby |
| Boot time (tBOOT) | ≤ 1.2 ms after XSHUT rises |
| Package | Optical LGA12, 4.4 × 2.4 × 1.0 mm |

## Quick start

**Python (MicroPython)**
```python
from machine import I2C
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.tof.vl53l0x import VL53L0XMinimal

i2c = I2C(0, freq=400_000)
connection = I2CConnection(i2c, 0x29)
tof = VL53L0XMinimal(connection)

d = tof.distance()          # mm, single-shot (~33 ms)
if tof.range_valid():
    print(d, "mm")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "VL53L0X.h"

VL53L0XMinimal* tof = nullptr;

void setup() {
    Serial.begin(115200);
    Wire.begin();
    // The constructor runs the full init sequence over I²C, so build it after Wire.begin().
    static I2CConnection connection(Wire, 0x29);
    static VL53L0XMinimal instance(connection);
    tof = &instance;
}
void loop() {
    uint16_t d = tof->distance();
    if (tof->rangeValid()) Serial.println(d);
    delay(100);
}
```

**Rust (Linux)**
```rust
use linux_embedded_hal::{Delay, I2cdev};
use periph::chips::tof::Vl53l0xMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut tof = Vl53l0xMinimal::new(dev, 0x29, Delay).unwrap();
let d = tof.distance().unwrap();
println!("{} mm (valid: {})", d, tof.range_valid());
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x29, nil, nil)
sensor, _ := tof.NewVL53L0XMinimal(connection)
d, _ := sensor.Distance()
fmt.Println(d, "mm (valid:", sensor.RangeValid(), ")")
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.tof.VL53L0XMinimal;

var connection = new I2CConnection(1, 0x29);
var sensor = new VL53L0XMinimal(connection);
int d = sensor.distance();
System.out.println(d + " mm (valid: " + sensor.rangeValid() + ")");
connection.close();
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { VL53L0XMinimal } = require('periph/src/chips/tof/vl53l0x');

const connection = new I2CConnection(1, 0x29);
const sensor = new VL53L0XMinimal(connection);

(async () => {
    await sensor.init();
    const d = await sensor.distance();
    console.log(d, 'mm (valid:', await sensor.rangeValid(), ')');
    await connection.close();
})();
```

## Multiple sensors

Every VL53L0X powers up at `0x29`. Wire each sensor's XSHUT to a GPIO (the `Connection`'s
`en_pin`), hold them all low, then release them one at a time and call `set_address()` on
each before releasing the next. The address is lost on power-down or XSHUT low.

## Sigrok decoder

Decoder `vl53l0x` (`sigrok/vl53l0x/`) stacks on the `i2c` decoder and matches `0x29` (or a
configured re-assigned address). It tracks the page-select register `0xFF` so the private
register bank accesses used by the init/stop-variable sequences are not mistaken for
page-0 registers. See [[Sigrok]] for installing and running decoders in PulseView /
sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `data` | Ranging start/stop mode, sequence steps, interrupt config and thresholds, timing-budget/VCSEL registers, signal-rate limit, offset, address changes; result-block reads decoded to distance, range status, signal/ambient rate |
| Status | `status` | Interrupt status reads and clears, model/revision ID reads |
| Private | `private` | Private-bank sequences (stop variable, SPAD info, tuning table) |
| Timing | `timing` | `single_ranging_start`/`single_ranging_done` pair bounding a single-shot measurement |
| Warnings | `warning` | Wrong model ID, ranging start without stop-variable write, continuous-ranging start written while a private page / power-force bank is selected |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
