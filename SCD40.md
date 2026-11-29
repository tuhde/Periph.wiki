# SCD40 — CO₂ sensor (400–2000 ppm)

**Manufacturer:** Sensirion  
**Category:** `gas`  
**Transports:** I²C  
**Datasheet:** `datasheets/gas/scd4x.pdf`  
**Spec:** `specs/gas/scd40.md`

Photoacoustic NDIR CO₂ sensor with SHT4x humidity/temperature sensor; periodic (5 s) and low-power (30 s) measurement, ASC and FRC calibration.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x62` (fixed, ≤ 100 kHz) |
| Supply | 2.4–5.5 V, peak 175 mA at 3.3 V |
| CO₂ | 0–40 000 ppm, ±(50 ppm + 5 %) at 400–2000 ppm |
| Humidity / temperature | ±6 %RH / ±0.8 °C (15–35 °C) |
| Modes | Periodic 5 s, low-power periodic 30 s |
| Data | 16-bit words with CRC-8 |

## Notes

- Settings are only accepted in idle mode (`stop_periodic_measurement`, then wait 500 ms).
- `persist_settings` stores offset, altitude and ASC in the EEPROM (≥ 2000 writes).
- The SCD41 shares the datasheet and adds single-shot mode.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Quick start (Python)

```python
from machine import I2C, Pin
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.gas.scd40 import SCD40Full

i2c = I2C(0, sda=Pin(21), scl=Pin(22), freq=100_000)
sensor = SCD40Full(I2CConnection(i2c, 0x62))   # stops, reads serial, starts 5 s periodic mode

r = sensor.read()                    # waits for the next sample
print(r['co2_ppm'], r['temperature_c'], r['humidity_rh'])

sensor.set_temperature_offset(4.0)   # K, idle only: driver stops/restarts transparently
sensor.set_ambient_pressure(101325)  # Pa (sent as hPa), allowed while measuring
sensor.start_low_power_periodic()    # about one sample every 30 s
print(hex(sensor.serial_number()))
```

## Driver notes

- Python initialises in the constructor; C++, Node.js, Rust, Go (`Init()`) and the JVM run `init()`. Init sends `stop_periodic_measurement`, waits 500 ms, reads the serial number and starts periodic measurement.
- The Full driver tracks the running mode; every idle-only command (all setters/getters except `set_ambient_pressure`, plus FRC, persist, serial number, self test, factory reset, reinit) stops the measurement (500 ms, the pending sample is lost) and restarts the same mode afterwards — even if the command failed.
- `read()` polls the data-ready status every 100 ms for up to 6 s (35 s in low-power mode); data ready = 11 low bits of `0xE4B8` not all 0.
- Ranges: temperature offset 0–174.99 K, ambient pressure 0–6 553 549 Pa, altitude and FRC target 0–65535; a failed FRC (`0xFFFF`) raises / returns an error.
- `persist_settings` is never sent automatically (EEPROM wear); the examples skip it, FRC and factory reset by default.
- The datasheet's `read_measurement` example prints the first CRC as `0x7B`; the correct value is `0x33`.
- Node-RED nodes: `scd40` and `scd40-device` (bus, mode, temperature offset, altitude; offset/altitude written to RAM at deploy only when they differ).
- The sigrok decoder warns on CRC errors, commands not allowed during measurement, reads before the execution time and a failed FRC.
- The UIFlow 2 `.m5b2` was generated, not built in the Block Designer; nothing was verified on hardware.
