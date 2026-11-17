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
| — | — | — | — | — | — | — | — |
