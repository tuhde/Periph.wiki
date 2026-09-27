# VL53L1X — Long-Distance Time-of-Flight Ranging Sensor

**Manufacturer:** STMicroelectronics
**Category:** `tof`
**Transports:** I²C
**Datasheet:** `datasheets/tof/vl53l1x.pdf`
**Spec:** `specs/tof/vl53l1x.md` (family base: `specs/tof/_vl53_base.md`)

Long-distance Time-of-Flight laser-ranging module with a 940 nm Class 1 VCSEL emitter, a
16 × 16 SPAD receiving array behind an integrated lens, and an embedded ranging
microcontroller. Measures absolute distance up to 4 m at up to 50 Hz, largely independent
of target colour. Two distance modes (short ≈ 1.3 m, robust in sunlight; long ≈ 3.6–4 m in
the dark), a 15–500 ms timing budget, and a programmable **region of interest** (4 × 4 to
16 × 16 SPADs, movable across the array) to narrow the 27° field of view or build virtual
multizone beams. GPIO1 interrupt (new sample ready or below/above/outside/inside distance
thresholds), XSHUT hardware standby, and a volatile programmable I²C address.

**Pin-to-pin compatible with the [[VL53L0X]]**, and the two drivers share a common
`VL53Base` (register access, polling, boot, interrupt delivery, re-addressing) and the same
family API — `distance()`, `range_valid()`, `start_continuous()`, `read_measurement()`,
thresholds, offset — so switching sensors is mostly a constructor change.

The datasheet has no register map — the spec derives registers, the default configuration
block and all sequences from ST's Ultra Lite Driver (STSW-IMG009 / UM2510). Registers use a
**16-bit index** (the VL53L0X uses 8-bit).

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x29` default (datasheet: 8-bit `0x52`); programmable, volatile (resets on power-up/XSHUT) |
| I²C max clock | 400 kHz |
| Register index | 16-bit, big-endian multi-byte values |
| Range | short mode ≈ 1.36 m; long mode ≈ 3.6 m dark / 0.73 m strong ambient (100 ms, white target); up to 4 m at 140 ms+ |
| Ranging frequency | up to 50 Hz |
| Field of view | 27° full; programmable ROI 4 × 4 … 16 × 16 SPADs (≈15–27°) |
| Timing budget | 15 ms (short mode only), 20, 33, 50, 100 (default), 200, 500 ms |
| Distance modes | short, long (default) |
| Emitter | 940 nm VCSEL, Class 1 (IEC 60825-1:2014) |
| Supply voltage | 2.6–3.5 V (AVDD) |
| Current | 16 mA avg ranging (long mode), 40 mA peak; 5 µA HW standby, 6 µA SW standby |
| Boot time (tBOOT) | ≤ 1.2 ms after XSHUT rises |
| Package | Optical LGA12, 4.9 × 2.5 × 1.56 mm |

## Quick start

**Python (MicroPython)**
```python
from machine import I2C
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.tof.vl53l1x import VL53L1XMinimal

i2c = I2C(0, freq=400_000)
connection = I2CConnection(i2c, 0x29)
tof = VL53L1XMinimal(connection)

d = tof.distance()          # mm, single-shot (~100 ms, long mode)
if tof.range_valid():
    print(d, "mm")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "VL53L1X.h"

VL53L1XMinimal* tof = nullptr;

void setup() {
    Serial.begin(115200);
    Wire.begin();
    // The constructor runs the full init sequence over I²C, so build it after Wire.begin().
    static I2CConnection connection(Wire, 0x29);
    static VL53L1XMinimal instance(connection);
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
use periph::chips::tof::Vl53l1xMinimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut tof = Vl53l1xMinimal::new(dev, 0x29, Delay).unwrap();
let d = tof.distance().unwrap();
println!("{} mm (valid: {})", d, tof.range_valid());
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x29, nil, nil)
sensor, _ := tof.NewVL53L1XMinimal(connection)
d, _ := sensor.Distance()
fmt.Println(d, "mm (valid:", sensor.RangeValid(), ")")
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.tof.VL53L1XMinimal;

var connection = new I2CConnection(1, 0x29);
var sensor = new VL53L1XMinimal(connection);
int d = sensor.distance();
System.out.println(d + " mm (valid: " + sensor.rangeValid() + ")");
connection.close();
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { VL53L1XMinimal } = require('periph/src/chips/tof/vl53l1x');

const connection = new I2CConnection(1, 0x29);
const sensor = new VL53L1XMinimal(connection);

(async () => {
    await sensor.init();
    const d = await sensor.distance();
    console.log(d, 'mm (valid:', await sensor.rangeValid(), ')');
    await connection.close();
})();
```

## Multiple sensors

Every VL53L1X (and VL53L0X) powers up at `0x29`. Wire each sensor's XSHUT to a GPIO (the
`Connection`'s `en_pin`), hold them all low, then release them one at a time and call
`set_address()` on each before releasing the next. The address is lost on power-down or
XSHUT low. VL53L0X and VL53L1X sensors can share a bus this way.

## Sigrok decoder

Decoder `vl53l1x` (`sigrok/vl53l1x/`) stacks on the `i2c` decoder and matches `0x29` (or a
configured re-assigned address). It assembles the 16-bit register index and follows
auto-increment, so result-block bursts are split into named fields. See [[Sigrok]] for
installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `data` | Ranging start/stop mode, interrupt config and thresholds, timing budget and distance mode, inter-measurement period, signal/sigma thresholds, ROI, offset, crosstalk, address changes; result-block reads decoded to distance, range status, signal/ambient rate, SPAD count |
| Status | `status` | Data-ready (GPIO line) reads, interrupt clears, firmware boot status, model/module/revision ID reads |
| Config | `config` | The 91-byte default configuration write summarised as one annotation |
| Timing | `timing` | `single_ranging_start`/`single_ranging_done` pair bounding a single-shot measurement |
| Warnings | `warning` | Wrong model ID, single-byte (VL53L0X-style) register index, ranging start without interrupt clear, invalid GPIO mux bits |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
