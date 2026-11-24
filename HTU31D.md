# HTU31D — Humidity / temperature

**Manufacturer:** TE Connectivity (Measurement Specialties)  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/htu31d.pdf`  
**Spec:** `specs/humidity/htu31d.md`

Digital humidity and temperature sensor with selectable oversampling, CRC and heater.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x40` (IC_Add = GND) / `0x41` (IC_Add = VDD) |
| Supply | 3.0–5.5 V (5 V typ.) |
| Resolution | Humidity 0.007–0.020 %RH, temperature 0.012–0.040 °C (OSR 3…0) |
| Conversion | 1.11–8.34 ms (RH) + 1.57–11.98 ms (T) typ. |
| Commands | conversion `0x40`+, read T&RH `0x00`, read RH `0x10`, heater `0x04`/`0x02`, reset `0x1E` |
| CRC | CRC-8, polynomial `0x31` |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Quick start

The Minimal driver sends a soft reset in `init()`, then each `read()` runs one conversion at the highest resolution (OSR 3 / 3), waits 25 ms and returns temperature and humidity with both CRC-8 bytes verified (humidity clamped to 0–100 %RH). The Full driver adds single and raw readings, separate humidity/temperature oversampling, a non-blocking `start_conversion` / `read_result` pair, the heater, the diagnostic byte and flags, the serial number, soft reset and the dew point. Hardware testing is pending.

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.humidity.htu31d import HTU31DMinimal
import time

connection = I2CConnection(0x40)         # Create I²C connection, (addr=0x40) → Connection
sensor = HTU31DMinimal(connection)       # Create HTU31D driver, (connection) → None
sensor.init()                            # Soft reset, () → None

while True:
    m = sensor.read()                    # Read temperature and humidity, () → dict {temperature_c °C, humidity_pct %RH}
    print('%.2f C, %.1f %%RH' % (m['temperature_c'], m['humidity_pct']))
    time.sleep(2)
```

**Node.js**
```js
const { HTU31DMinimal } = require('periph/src/chips/humidity/htu31d');
// connection: an I²C connection bound to 0x40 or 0x41
const sensor = new HTU31DMinimal(connection);
await sensor.init();                     // Soft reset, () → void
const m = await sensor.read();           // () → {temperature_c °C, humidity_pct %RH}
```

**Full driver (Python)**
```python
sensor = HTU31DFull(connection)
sensor.set_resolution(1, 2)              # OSR 1 for humidity, 2 for temperature
sensor.set_heater(True)                  # drive off condensation
print(sensor.diagnostic_flags(), sensor.serial_number(), sensor.dew_point())
```

Notes: the chip is command driven (no register pointer); reads must end with NACK + STOP. The serial-number byte layout and the diagnostic read are to be confirmed on hardware. `0x40` is shared with HDC1008/HDC1080/HTU21D/Si7021 and the INA2xx family, so probe only with `active=True`.

Node-RED: `htu31d` + `htu31d-device` nodes in `node-red-contrib-periph-humidity`. Examples for every language are in `<lang>/examples/.../humidity/htu31d/{minimal,complete,demo}`.
