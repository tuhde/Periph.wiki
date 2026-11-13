# SHT31 — Humidity and Temperature Sensor

**Manufacturer:** Sensirion  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/sht31.pdf`  
**Spec:** `specs/humidity/sht31.md`

SHT3x-DIS digital humidity and temperature sensor with 16-bit results, single-shot and periodic acquisition, CRC-8, heater and a status register.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x44` (ADDR low) / `0x45` (ADDR high) |
| Supply | 2.4–5.5 V |
| Max I²C clock | 1 MHz |
| Accuracy | ±2 %RH, ±0.2 °C (typ.) |
| Measurement time | 4 / 6 / 15 ms max (low / medium / high repeatability) |
| Periodic rates | 0.5, 1, 2, 4, 10 mps (+ ART 4 Hz) |
| CRC | CRC-8, polynomial `0x31`, init `0xFF` |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
