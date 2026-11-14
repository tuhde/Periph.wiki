# STDS75 — Digital Temperature Sensor and Thermal Watchdog

**Manufacturer:** STMicroelectronics  
**Category:** `temperature`  
**Transports:** I²C  
**Datasheet:** `datasheets/temperature/stds75.pdf`  
**Spec:** `specs/temperature/stds75.md`

LM75-compatible digital temperature sensor with 9–12-bit resolution (0.5 °C to 0.0625 °C), thermostat OS/INT output (TOS/THYS), −55…+125 °C and 2.7–5.5 V.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x48`–`0x4F` (A2, A1, A0) |
| Resolution | 9 (default) / 10 / 11 / 12 bit |
| Conversion time | 150 / 300 / 600 / 1200 ms max |
| Accuracy | ±0.5 °C typ., ±2 °C max (−25…+100 °C) |
| Registers | TEMP `0x00`, CONF `0x01`, THYS `0x02`, TOS `0x03` |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
