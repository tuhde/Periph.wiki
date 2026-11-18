# SGP40 — Indoor Air Quality Sensor for VOC Measurements

**Manufacturer:** Sensirion  
**Category:** `gas`  
**Transports:** I²C  
**Datasheet:** `datasheets/gas/sgp40.pdf`  
**Spec:** `specs/gas/sgp40.md`

MOx VOC sensor with temperature-controlled hotplate; raw signal in ticks (log of the resistance) with optional humidity compensation, VOC Index via Sensirion's Gas Index Algorithm.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x59` (fixed, ≤ 400 kHz) |
| Supply | 1.7–3.6 V (VDD and VDDH together), 2.6 mA at 3.3 V |
| Raw signal | `SRAW_VOC` 0–65535 ticks, 25 ms measurement |
| VOC Index | 1–500 (algorithm, 1 sample/s) |
| Warm-up | < 60 s for VOC events, < 1 h for full specification |
| Data | 16-bit words with CRC-8; commands without CRC |

## Notes

- Soft reset is an I²C general call (`0x00 0x06`) and resets every device on the bus.
- The Gas Index Algorithm is a separate Sensirion library, not described in the datasheet.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
