# SGP30 — Gas Sensor (TVOC, CO₂eq)

**Manufacturer:** Sensirion  
**Category:** `gas`  
**Transports:** I²C  
**Datasheet:** `datasheets/gas/sgp30.pdf`  
**Spec:** `specs/gas/sgp30.md`

Multi-pixel MOx sensor with on-chip air-quality algorithm: TVOC and CO₂eq every second, baseline read/restore and humidity compensation, raw H₂/ethanol signals.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x58` (fixed, ≤ 400 kHz) |
| Supply | 1.62–1.98 V (1.8 V part) |
| Output | TVOC 0–60000 ppb, CO₂eq 400–60000 ppm |
| Cadence | `Measure_air_quality` every 1 s; 15 s initialisation |
| Data | 16-bit words with CRC-8 |

## Notes

- `Init_air_quality` is required after every power-up or reset.
- Humidity is an absolute value in g/m³ (8.8 fixed point).
- Soft reset is an I²C general call affecting the whole bus.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
