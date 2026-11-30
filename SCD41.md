# SCD41 — CO₂ sensor (400–5000 ppm, single shot)

**Manufacturer:** Sensirion  
**Category:** `gas`  
**Transports:** I²C  
**Datasheet:** `datasheets/gas/scd4x.pdf`  
**Spec:** `specs/gas/scd41.md`

High-accuracy variant of the SCD40 with an additional low-power single-shot mode (on-demand CO₂ + RHT or RHT only).

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x62` (fixed, ≤ 100 kHz) |
| Supply | 2.4–5.5 V, peak 175 mA at 3.3 V |
| CO₂ | 0–40 000 ppm, ±(40 ppm + 5 %) at 400–5000 ppm |
| Humidity / temperature | ±6 %RH / ±0.8 °C (15–35 °C) |
| Modes | Periodic 5 s, low-power periodic 30 s, single shot (5 s / 50 ms RHT only) |
| Data | 16-bit words with CRC-8 |

## Notes

- Discard the first two single-shot readings after a power cycle.
- The datasheet is shared with the SCD40 (`datasheets/gas/scd4x.pdf`).

## Quick start (Python)

```python
from machine import I2C, Pin
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.gas.scd41 import SCD41Full

i2c = I2C(0, sda=Pin(21), scl=Pin(22), freq=100_000)
sensor = SCD41Full(I2CConnection(i2c, 0x62))   # stops, reads serial, starts 5 s periodic mode

r = sensor.read()                    # waits for the next sample
print(r['co2_ppm'], r['temperature_c'], r['humidity_rh'])

sensor.stop_periodic()               # idle the sensor between shots
co2, t, rh = sensor.measure_single_shot()      # 5 s, on demand
t, rh = sensor.measure_single_shot_rht_only()  # 50 ms, CO2 not measured
```

Other languages use the same API in their own naming (`measure_single_shot(m)` / `measure_single_shot_rht_only(t, rh)` → `bool` in C++, `measure_single_shot()` → `Measurement` / `(f32, f32)` in Rust, `MeasureSingleShot()` / `MeasureSingleShotRHTOnly()` in Go, `await sensor.measureSingleShot()` in Node.js, `measureSingleShot()` / `measureSingleShotRhtOnly()` on the JVM).

## Driver notes

- Same command set and driver structure as [[SCD40]]; see its driver notes for init, idle handling, `read()` polling and argument ranges.
- The single-shot commands are idle-only: called during a periodic measurement, the driver stops it (500 ms), measures and restarts the same mode afterwards. Call `stop_periodic()` first to keep the sensor idle between shots.
- `measure_single_shot` waits 5 s, `measure_single_shot_rht_only` 50 ms, then reads the 9-byte measurement with CRC checks; the RHT-only CO₂ word (0) is dropped.
- Node-RED nodes: `scd41` and `scd41-device` (bus, mode, temperature offset, altitude).
- The sigrok decoder `scd41` also warns when a command follows a single shot before its measurement time.
- The UIFlow 2 `.m5b2` was generated, not built in the Block Designer; nothing was verified on hardware.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
