# HS30xx — Relative Humidity and Temperature Sensor (HS3001/3002/3003)

**Manufacturer:** Renesas  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/hs30xx.pdf`  
**Spec:** `specs/humidity/hs30xx.md`

Fully calibrated relative humidity and temperature sensor with 8/10/12/14-bit programmable resolution. A measurement request (address-only write) wakes the sensor; the data fetch returns 4 bytes whose top two bits flag stale data. Resolution and ID are in NVM (programming mode within 10 ms after power-up). The CRC/periodic/alert sibling is the [[HS40xx]].

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x44` (default) |
| I²C max clock | 400 kHz |
| Resolution | 8/10/12/14 bit, independent for RH and T |
| Measurement time | 35 ms RH+T at 14 bit (incl. wake-up) |
| Supply | 2.3–5.5 V |
| Conversion | RH = raw/16383·100, T = raw/16383·165 − 40 |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
