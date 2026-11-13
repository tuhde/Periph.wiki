# LM75B — Digital Temperature Sensor and Thermal Watchdog

**Manufacturer:** NXP Semiconductors  
**Category:** `temperature`  
**Transports:** I²C  
**Datasheet:** `datasheets/temperature/lm75b.pdf`  
**Spec:** `specs/temperature/lm75b.md`

Digital temperature sensor with an 11-bit (0.125 °C) result, programmable overtemperature shutdown threshold and hysteresis, and an open-drain OS output (comparator or interrupt mode, selectable polarity, fault queue 1/2/4/6). Register-compatible with the LM75.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C addresses | `0x48`–`0x4F` (A0–A2) |
| I²C max clock | 400 kHz |
| Resolution | 11-bit, 0.125 °C; limits 9-bit, 0.5 °C |
| Accuracy | ±2 °C (−25…+100 °C), ±3 °C (−55…+125 °C) |
| Conversion period | 100 ms (10 ms active) |
| Supply | 2.8–5.5 V; 0.2 µA shutdown |
| Defaults | Tos 80 °C, Thyst 75 °C, comparator mode, OS active low |

## Registers

`0x00` Temp (R), `0x01` Conf (R/W), `0x02` Thyst (R/W), `0x03` Tos (R/W).

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
