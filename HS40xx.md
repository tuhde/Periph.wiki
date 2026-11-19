# HS40xx — High-Performance Relative Humidity and Temperature Sensor (HS4001/HS4003)

**Manufacturer:** Renesas  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/hs40xx.pdf`  
**Spec:** `specs/humidity/hs40xx.md`

Automotive-grade humidity and temperature sensor with 8–14-bit resolution, hold/no-hold measurement commands, CRC-8, periodic measurement mode, an ALERT pin with programmable thresholds and hysteresis, a sensor ID command and soft reset. Sibling of the [[HS30xx]].

> **Variants:** only **HS4001** and **HS4003** are implemented (`HS4001*` and `HS4003*` are aliases of `HS40xxMinimal` / `HS40xxFull`). HS4002 and the HS401x variants are only physically different versions of the same part (housing / waterproofing) and therefore get no separate alias or class.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x54` |
| I²C max clock | 400 kHz (≥ 200 kHz in hold mode) |
| Resolution | 8/10/12/14 bit |
| Measurement time | 1.70 ms RH+T at 14 bit (typical) |
| Supply | 1.71–3.6 V; 0.62 µA average at 1 Hz |
| CRC | poly `0x1D`, init `0xFF` over the 4 data bytes |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Quick start

HS4001 and HS4003 share one protocol, so one driver covers them. The Minimal driver reads temperature and humidity with one call: it sends the no-hold command `0xF5`, waits 3 ms, reads 5 bytes (retrying while the sensor NACKs the read header), verifies the CRC-8 and converts. Construction does no bus access. The Full driver adds single values, hold mode (`0xE5`), raw values, resolution (8/10/12/14 bit), configuration registers, periodic mode (0.5 / 1 / 2.5 s), alert thresholds with hysteresis, the ALERT pin interrupt, the sensor ID, soft reset and the dew point.

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.humidity.hs40xx import HS40xxMinimal

connection = I2CConnection(0x54)               # Create I²C connection, (addr=0x54) → Connection
sensor = HS40xxMinimal(connection)             # Create HS40xx driver, (connection) → None

d = sensor.read()                              # Read temperature and humidity, () → dict {temperature_c, humidity_pct}
print(d['temperature_c'], d['humidity_pct'])
```

**Node.js**
```js
const { HS40xxMinimal } = require('periph/src/chips/humidity/hs40xx');
// connection: an I²C connection bound to 0x54
const sensor = new HS40xxMinimal(connection);
const { temperature_c, humidity_pct } = await sensor.read();
```

**Full driver (Python): humidity watchdog with the ALERT pin**
```python
from periph.chips.humidity.hs40xx import HS40xxFull

sensor = HS40xxFull(connection)
sensor.set_alert_thresholds(rh_high=60.0, rh_high_reset=55.0)   # %RH trigger / reset thresholds
sensor.enable_interrupt(sensor.SOURCE_RH_HIGH)                  # alert source bitmask
sensor.start_periodic(1)                                        # 0.5, 1 or 2.5 s
print(sensor.read_periodic())                                   # {temperature_c, humidity_pct, status}
sensor.stop_periodic()
```

Registers are volatile (they return to the defaults whenever the supply is cut or after `soft_reset()`); alerts are only evaluated in periodic mode.

Examples for every language are in `<lang>/examples/.../humidity/hs40xx/{minimal,complete,demo}`.
