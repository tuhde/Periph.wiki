# AHT20 — Temperature and Humidity Sensor

**Manufacturer:** ASAIR (Guangzhou Aosong Electronics)  
**Category:** `environmental`  
**Transports:** I²C  
**Datasheet:** `datasheets/environmental/aht20.pdf`  
**Spec:** `specs/environmental/aht20.md`

Fully calibrated digital temperature and humidity sensor in a 3×3×1.0 mm DFN-6 package; successor of the [[AHT10]] and protocol sibling of the [[AHT21]]. Calibrated 20-bit values over I²C, command-based protocol (no register map), optional CRC-8.

> Measures temperature and humidity only (no pressure).

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x38` (fixed) |
| I²C max clock | 400 kHz |
| Humidity | 0–100 %RH, 0.024 %RH resolution, ±2 %RH typ. |
| Temperature | −40–85 °C, 0.01 °C resolution, ±0.3 °C typ. |
| Measurement time | > 80 ms |
| Supply voltage | 2.2–5.5 V |

## Commands

`0x71` read status, `0xAC 0x33 0x00` trigger, `0xBA` soft reset, `0x1B/0x1C/0x1E` calibration init (only if uncalibrated); status byte: BUSY (bit 7), CAL (bit 3); ready when `(status & 0x18) == 0x18`.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
