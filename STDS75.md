# STDS75 — Digital Temperature Sensor and Thermal Watchdog

**Manufacturer:** STMicroelectronics  
**Category:** `temperature`  
**Transports:** I²C  
**Datasheet:** `datasheets/temperature/stds75.pdf`  
**Spec:** `specs/temperature/stds75.md`

LM75-compatible digital temperature sensor with 9–12-bit resolution (0.5 °C to 0.0625 °C), thermostat OS/INT output (TOS/THYS), −55…+125 °C and 2.7–5.5 V.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x48`–`0x4F` (A2, A1, A0) |
| Resolution | 9 (default) / 10 / 11 / 12 bit |
| Conversion time | 150 / 300 / 600 / 1200 ms max |
| Accuracy | ±0.5 °C typ., ±2 °C max (−25…+100 °C) |
| Registers | TEMP `0x00`, CONF `0x01`, THYS `0x02`, TOS `0x03` |

## Driver notes

- `*Minimal` makes no bus access: the power-on state (9-bit, continuous conversion, comparator mode, TOS 80 °C, THYS 75 °C) already serves the primary use case. `read_temperature()` returns °C from the 16-bit `TEMP` word (`signed16 / 256`); the LSB follows the resolution (0.5 °C at 9 bit).
- `*Full` adds `read_raw`, `read_config` / `write_config`, `set_resolution` / `get_resolution` / `conversion_time` (0.15 / 0.3 / 0.6 / 1.2 s), `set_tos` / `get_tos`, `set_thys` / `get_thys` (rounded to 0.0625 °C, −55…+125 °C), `set_fault_tolerance` (1, 2, 4, 6), `set_polarity`, `set_thermostat_mode`, `shutdown` / `wake` / `is_shutdown` and the interrupt API (`poll_interrupt`, `on_interrupt`, `off_interrupt`).
- Every configuration change is a read-modify-write on a shadow of `CONF`; bit 7 is reserved and always written as 0.
- Do not read faster than the conversion time: a read that overlaps a finished conversion returns the previous value.
- There is no alert status bit, so `poll_interrupt` models the OS/INT state in software (active above TOS, inactive again at or below THYS; the fault tolerance is not modelled). It reads `TEMP`, which also clears an interrupt-mode alert.
- Without an INT pin on the connection, the Python and JVM drivers poll `poll_interrupt` once per conversion time for `on_interrupt`; the C++ driver needs an INT pin.
- The chip has no identity register; at `0x48`–`0x4F` it cannot be told apart from the LM75B, TMP102 or TMP117 by probing.
- The sigrok conformance checker defines no checks: the chip converts continuously and exposes no start/done marker on the bus.

## Quick start

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.temperature.stds75 import STDS75Full

sensor = STDS75Full(I2CConnection(0x48))
sensor.set_resolution(12)
print(sensor.read_temperature(), "degC")   # one new value per sensor.conversion_time()
```

**C++ (Arduino)**
```cpp
#include <Periph.h>

I2CConnection conn(Wire, 0x48);
STDS75Full sensor(conn);

sensor.init();
sensor.setResolution(12);
float t = sensor.readTemperature();   // degC
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { STDS75Full } = require('periph/src/chips/temperature/stds75');

const sensor = new STDS75Full(new I2CConnection(1, 0x48));
await sensor.init();
await sensor.setResolution(12);
const t = await sensor.readTemperature();   // degC
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::temperature::Stds75Full;

let dev = I2cdev::new("/dev/i2c-1").expect("open i2c bus");
let mut sensor = Stds75Full::new(dev, 0x48).expect("init STDS75");
sensor.set_resolution(12).ok().expect("set_resolution");
let t = sensor.read_temperature().expect("read");   // degC
```

**Go**
```go
conn, _ := connection.NewI2CConnection(1, 0x48, nil, nil)
sensor, _ := temperature.NewSTDS75Full(conn)
_ = sensor.SetResolution(12)
t, _ := sensor.ReadTemperature()   // degC
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.6.1
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.temperature.STDS75Full;

try (var conn = new I2CConnection(1, 0x48)) {
    var sensor = new STDS75Full(conn);
    sensor.setResolution(12);
    double t = sensor.readTemperature();   // degC
}
```

## Node-RED

Node `stds75` (package `node-red-contrib-periph-temperature`) outputs `msg.payload = { temperature }` in °C. The device configuration holds the I²C bus, the address (`0x48`–`0x4F`) and the resolution (default 9 bit).

## Sigrok decoder

Decoder `stds75` (`sigrok/stds75/`) stacks on the `i2c` decoder and recognizes `0x48`–`0x4F`. See [[Sigrok]] for installing and running decoders.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | register read/write | `TEMP` in °C (`signed16 / 256`), `TOS` / `THYS` in °C (12 bits in bits 15:4) |
| Data | pointer write | Register pointer set |
| Status | `CONF` | `RC`, `FT`, `POL`, `M`, `SD` decoded |
| Warnings | `warning` | Write to the read-only `TEMP`, pointer above `0x03`, reserved `CONF` bit 7, 1-byte reads |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
