# SHTC3 — Humidity and Temperature Sensor

**Manufacturer:** Sensirion  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/shtc3.pdf`  
**Spec:** `specs/humidity/shtc3.md`

Ultra-low-power digital humidity and temperature sensor (±2 %RH, ±0.2 °C typical) in a 2 × 2 mm DFN. 16-bit commands, CRC-8 on every result word, normal and low-power measurement modes, sleep mode (0.3 µA) with a wake-up command.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x70` (fixed) |
| I²C max clock | 1 MHz (Fast Mode Plus) |
| Range | 0–100 %RH, −40…+125 °C |
| Measurement time | 10.8 ms normal, 0.7 ms low power (typ.) |
| Supply | 1.62–3.6 V |
| Identity | read-ID `0xEFC8`: `(id & 0x083F) == 0x0807` |

## Commands

Wake-up `0x3517`, sleep `0xB098`, soft reset `0x805D`, read ID `0xEFC8`, measurements `0x7866` (T first, no stretching, normal) and seven siblings.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
