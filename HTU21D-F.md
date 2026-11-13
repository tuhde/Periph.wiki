# HTU21D-F — Humidity and Temperature Sensor

**Manufacturer:** Measurement Specialties (TE Connectivity)  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/htu21df.pdf`  
**Spec:** `specs/humidity/htu21df.md`

Digital relative-humidity and temperature sensor (±2 %RH, ±0.3 °C) with selectable resolution, on-chip heater, end-of-battery flag and CRC-8; PTFE-filtered variant of the HTU21D.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x40` (fixed) |
| Supply | 1.5–3.6 V |
| Resolution | RH 12 bit / T 14 bit (default); 8/12, 10/13, 11/11 selectable |
| Conversion (max) | 16 ms RH (12 bit), 50 ms T (14 bit) |
| Commands | `0xE3/0xE5` hold, `0xF3/0xF5` no hold, `0xE6/0xE7` user reg, `0xFE` reset |
| CRC | CRC-8, polynomial `0x131` |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
