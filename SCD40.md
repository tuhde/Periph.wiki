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
| — | — | — | — | — | — | — | — |
