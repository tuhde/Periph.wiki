# SCD30 — CO₂ sensor

**Manufacturer:** Sensirion  
**Category:** `gas`  
**Transports:** I²C (Modbus, PWM)  
**Datasheet:** `datasheets/gas/scd30.pdf`  
**Spec:** `specs/gas/scd30.md`

NDIR CO₂ sensor module with integrated humidity and temperature sensor.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x61` (clock stretching, ≤ 100 kHz) |
| Supply | 3.3–5.5 V, 19 mA average |
| CO₂ | 0–40 000 ppm, ±(30 ppm + 3 %) at 400–10 000 ppm |
| Temperature / RH | ±(0.4 °C + 0.023 × (T − 25 °C)), ±3 %RH |
| Interval | 2–1800 s, float32 results with CRC-8 |
| Calibration | ASC, FRC, altitude / pressure, temperature offset |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Quick start (Python)

```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.gas.scd30 import SCD30Full

sensor = SCD30Full(I2CConnection(0x61))       # reads firmware + interval, starts measuring
print(sensor.read())                          # {co2_ppm, temperature_c, humidity_rh}, waits for the next sample
sensor.set_temperature_offset(2.0)            # self-heating compensation, K (stored in the module)
sensor.set_altitude(250)                      # m above sea level
sensor.start(101325)                          # or: ambient pressure in Pa (sent as mbar)
print(sensor.data_ready(), sensor.read_measurement())
sensor.set_auto_calibration(False)            # ASC needs fresh air weekly; use FRC in sealed rooms
```

## Driver notes

- Plain `Connection` command protocol: 16-bit command, optional argument + CRC-8; responses read ≥ 3 ms later, every word CRC-checked. A CRC error rejects the whole response.
- Python does the start-up (firmware, interval, start) in the constructor; C++, Node.js, Rust, Go and the JVM in `init()`. Stored settings (interval, ASC, FRC, offset, altitude) are never rewritten on start-up.
- `read()` polls data-ready every 100 ms for up to the interval plus 1 s (Rust counts polls, `embedded-hal` has no clock).
- Pressure is given in Pa (0 or 70 000–140 000) and rounded half up to mbar; the temperature offset is 0–655.35 K (no negative values). Out-of-range arguments are rejected before any bus traffic (C++: `false`, `ERR_ARG`).
- `soft_reset` waits 2 s and restarts a running measurement with the same pressure.
- The module stretches SCL up to ~150 ms; on a Raspberry Pi lower the bus to 50 kHz or use a bit-banged bus if reads fail.
- Node-RED: `scd30` + `scd30-device` nodes (bus, interval, altitude); interval/altitude are written at deploy only when they differ.
- UIFlow: the UIFlow 2 `.m5b2` was generated from the wrapper, not built in the Block Designer.
- Not verified on hardware: clock stretching on the Pi, FRC, pressure/altitude compensation and the soft-reset restart.
