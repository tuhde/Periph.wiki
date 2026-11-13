# AHT10 — Temperature and Humidity Sensor

**Manufacturer:** ASAIR (Guangzhou Aosong Electronics)  
**Category:** `environmental`  
**Transports:** I²C  
**Datasheet:** `datasheets/environmental/aht10.pdf`  
**Spec:** `specs/environmental/aht10.md`

Fully calibrated digital temperature and humidity sensor in a 4×5×1.6 mm DFN-6 package; predecessor of the AHT20/AHT21. Calibrated 20-bit values over I²C, command-based protocol (no register map), no CRC.

> Measures temperature and humidity only (no pressure). Supply **1.8–3.6 V** — do not use 5 V.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x38` (some modules offer `0x39` via ADR; unverified) |
| I²C max clock | 400 kHz |
| Humidity | 0–100 %RH, 0.024 %RH resolution, ±2 %RH typ. |
| Temperature | −40–85 °C, 0.01 °C resolution, ±0.3 °C typ. |
| Measurement time | > 75 ms |
| Supply voltage | 1.8–3.6 V |

## Commands

`0xE1 0x08 0x00` init, `0xAC 0x33 0x00` trigger, `0xBA` soft reset; status byte: BUSY (bit 7), MODE (6:5), CAL (bit 3).

## Differences from AHT20/AHT21

Init command `0xE1`, calibration mask `0x08`, 1.8–3.6 V supply, no CRC byte; frame and formulas are identical.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
