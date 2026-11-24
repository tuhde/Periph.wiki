# SHTC3 — Humidity and Temperature Sensor

**Manufacturer:** Sensirion  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/shtc3.pdf`  
**Spec:** `specs/humidity/shtc3.md`

Ultra-low-power digital humidity and temperature sensor (±2 %RH, ±0.2 °C typical) in a 2 × 2 mm DFN. 16-bit commands, CRC-8 on every result word, normal and low-power measurement modes, sleep mode (0.3 µA) with a wake-up command.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x70` (fixed) |
| I²C max clock | 1 MHz (Fast Mode Plus) |
| Range | 0–100 %RH, −40…+125 °C |
| Measurement time | 10.8 ms normal, 0.7 ms low power (typ.) |
| Supply | 1.62–3.6 V |
| Identity | read-ID `0xEFC8`: `(id & 0x083F) == 0x0807` |

## Commands

Wake-up `0x3517`, sleep `0xB098`, soft reset `0x805D`, read ID `0xEFC8`, measurements `0x7866` (T first, no stretching, normal) and seven siblings.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Notes

- The chip is command driven (no register pointer): each 16-bit command is its own I²C transaction and the result is read in a separate transaction.
- Every `read()` runs wake-up → measurement command → wait (13 ms normal, 1 ms low power; skipped with clock stretching) → 6-byte read → sleep. Both CRC-8 bytes (init `0xFF`) are verified; a bad CRC repeats the measurement once.
- A sleeping chip ignores everything except the wake-up command. The drivers track the sleep state and only send wake-up when needed; `set_sleep_between(false)` keeps the chip idle (higher supply current).
- `init()` always wakes first, soft-resets, checks the ID word (`(id & 0x083F) == 0x0807`) and goes back to sleep. A sleeping SHTC3 does not answer a registry probe.
- `0x70` is shared with the SHTC1 and with TCA9548/PCA9548-type I²C muxes (`0x70`–`0x77`).

## Quick start

The Minimal driver's `init()` wakes the chip, resets it, checks the ID and puts it to sleep; each `read()` returns temperature (°C) and relative humidity (%RH). The Full driver adds single values, raw codes, the low-power mode, the clock-stretching command set, sleep control, soft reset, the ID word and the dew point. Hardware testing is pending.

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.humidity.shtc3 import SHTC3Minimal
import time

connection = I2CConnection(0x70)         # Create I²C connection, (addr=0x70) → Connection
sensor = SHTC3Minimal(connection)        # Create SHTC3 driver, (connection) → None
sensor.init()                            # Soft reset and ID check, () → None

while True:
    m = sensor.read()                    # Read temperature and humidity, () → dict
    print('%.2f C, %.1f %%RH' % (m['temperature_c'], m['humidity_pct']))
    time.sleep(2)
```

**Node.js**
```js
const { SHTC3Minimal } = require('periph/src/chips/humidity/shtc3');
// connection: an I²C connection bound to 0x70
const sensor = new SHTC3Minimal(connection);
await sensor.init();                     // () → void
const { temperature_c, humidity_pct } = await sensor.read();
```

**Full driver (Python)**
```python
sensor = SHTC3Full(connection)
sensor.init()
sensor.set_low_power(True)               # 0.7 ms measurement
print(sensor.read())
print(hex(sensor.read_id()), sensor.dew_point())
sensor.sleep()
```

Node-RED: `shtc3` + `shtc3-device` nodes in `node-red-contrib-periph-humidity` (output `msg.payload.temperature_c` / `humidity_pct`, `msg.low_power` overrides the mode). Examples for every language are in `<lang>/examples/.../humidity/shtc3/{minimal,complete,demo}`.
