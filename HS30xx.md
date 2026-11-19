# HS30xx — Relative Humidity and Temperature Sensor (HS3001/3002/3003)

**Manufacturer:** Renesas  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/hs30xx.pdf`  
**Spec:** `specs/humidity/hs30xx.md`

Fully calibrated relative humidity and temperature sensor with 8/10/12/14-bit programmable resolution. A measurement request (address-only write) wakes the sensor; the data fetch returns 4 bytes whose top two bits flag stale data. Resolution and ID are in NVM (programming mode within 10 ms after power-up). The CRC/periodic/alert sibling is the [[HS40xx]].

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x44` (default) |
| I²C max clock | 400 kHz |
| Resolution | 8/10/12/14 bit, independent for RH and T |
| Measurement time | 35 ms RH+T at 14 bit (incl. wake-up) |
| Supply | 2.3–5.5 V |
| Conversion | RH = raw/16383·100, T = raw/16383·165 − 40 |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Quick start

HS3001, HS3002 and HS3003 share one protocol and differ only in accuracy class and housing, so one driver covers them; `HS3001*`, `HS3002*` and `HS3003*` are aliases of `HS30xxMinimal` / `HS30xxFull` in every language. The Minimal driver reads temperature and humidity with one call: it sends the measurement request (an address-only write), waits 40 ms, fetches 4 bytes and retries once if the status bits say stale. Construction does no bus access (bytes written within 10 ms of power-up could be taken as NVM programming commands). The Full driver adds single values, raw values with status, a wait override, NVM resolution and ID, and the dew point.

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.humidity.hs30xx import HS30xxMinimal

connection = I2CConnection(0x44)               # Create I²C connection, (addr=0x44) → Connection
sensor = HS30xxMinimal(connection)             # Create HS30xx driver, (connection) → None

d = sensor.read()                              # Read temperature and humidity, () → dict {temperature_c, humidity_pct}
print(d['temperature_c'], d['humidity_pct'])
```

**Node.js**
```js
const { HS30xxMinimal } = require('periph/src/chips/humidity/hs30xx');
// connection: an I²C connection bound to 0x44
const sensor = new HS30xxMinimal(connection);
const { temperature_c, humidity_pct } = await sensor.read();
```

**Full driver (Python): resolution in NVM**
```python
from periph.chips.humidity.hs30xx import HS30xxFull

sensor = HS30xxFull(connection)
def power_cycle():
    ...                                        # cut and restore the sensor supply (MOSFET or GPIO)
print(sensor.get_resolution(power_cycle))      # NVM resolution, (power_cycle) → (humidity_bits, temperature_bits)
sensor.set_resolution(12, 12, power_cycle)     # 8, 10, 12 or 14 bit per channel
sensor.set_measurement_wait(15)                # lower resolutions convert faster, (ms) → None
```

NVM access only works within 10 ms after power-up, so `get_resolution`, `set_resolution` and `read_id` need a `power_cycle` callback and fail without one. The conversion needs a real zero-length I²C write; the Go Linux connection was changed to send one.

Examples for every language are in `<lang>/examples/.../humidity/hs30xx/{minimal,complete,demo}`.
