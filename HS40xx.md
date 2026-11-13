# HS40xx — High-Performance Relative Humidity and Temperature Sensor (HS4001/4002/4003)

**Manufacturer:** Renesas  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/hs40xx.pdf`  
**Spec:** `specs/humidity/hs40xx.md`

Automotive-grade humidity and temperature sensor with 8–14-bit resolution, hold/no-hold measurement commands, CRC-8, periodic measurement mode, an ALERT pin with programmable thresholds and hysteresis, a sensor ID command and soft reset. Sibling of the [[HS30xx]].

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x54` |
| I²C max clock | 400 kHz (≥ 200 kHz in hold mode) |
| Resolution | 8/10/12/14 bit |
| Measurement time | 1.70 ms RH+T at 14 bit (typical) |
| Supply | 1.71–3.6 V; 0.62 µA average at 1 Hz |
| CRC | poly `0x1D`, init `0xFF` over the 4 data bytes |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
