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

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
