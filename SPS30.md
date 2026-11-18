# SPS30 — Particulate Matter Sensor

**Manufacturer:** Sensirion  
**Category:** `gas`  
**Transports:** I²C (UART)  
**Datasheet:** `datasheets/gas/sps30.pdf`  
**Spec:** `specs/gas/sps30.md`

Laser-scattering PM sensor with fan: mass concentration PM1/2.5/4/10, five number-concentration bins and typical particle size as float32 values, auto fan cleaning.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x69` (fixed, ≤ 100 kHz, `SEL` to GND) |
| Supply | 4.5–5.5 V, 60 mA in measurement |
| Mass range | 0–1000 µg/m³ |
| Sampling | 1 s, start-up < 8 s |
| Cleaning | Fan cleaning 10 s, default every 7 days |

## Notes

- Based on the preliminary datasheet version 0.9.
- The `SEL` pin must be tied to GND before power-up for I²C.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
