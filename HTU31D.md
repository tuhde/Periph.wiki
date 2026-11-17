# HTU31D — Humidity / temperature

**Manufacturer:** TE Connectivity (Measurement Specialties)  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/htu31d.pdf`  
**Spec:** `specs/humidity/htu31d.md`

Digital humidity and temperature sensor with selectable oversampling, CRC and heater.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x40` (IC_Add = GND) / `0x41` (IC_Add = VDD) |
| Supply | 3.0–5.5 V (5 V typ.) |
| Resolution | Humidity 0.007–0.020 %RH, temperature 0.012–0.040 °C (OSR 3…0) |
| Conversion | 1.11–8.34 ms (RH) + 1.57–11.98 ms (T) typ. |
| Commands | conversion `0x40`+, read T&RH `0x00`, read RH `0x10`, heater `0x04`/`0x02`, reset `0x1E` |
| CRC | CRC-8, polynomial `0x31` |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
