# LPS22HB — MEMS Nano Pressure Sensor

**Manufacturer:** STMicroelectronics  
**Category:** `pressure`  
**Transports:** I²C, SPI  
**Datasheet:** `datasheets/pressure/lps22hb.pdf`  
**Spec:** `specs/pressure/lps22hb.md`

Ultra-compact piezoresistive absolute pressure sensor (260–1260 hPa) with 24-bit pressure and 16-bit temperature output, ODR 1–75 Hz, one-shot mode, 32-slot FIFO, data-ready/FIFO/threshold interrupts. **Register-identical to the [[LPS33HW]]** (same `WHO_AM_I` = `0xB1`).

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C addresses | `0x5C` / `0x5D` (SA0) |
| Bus | I²C ≤ 400 kHz, SPI ≤ 10 MHz |
| Pressure | 260–1260 hPa, 4096 LSB/hPa |
| Temperature | 100 LSB/°C |
| Supply | 1.7–3.6 V; 12 µA at 1 Hz, 3 µA low-current, 1 µA power-down |
| Identity | `WHO_AM_I` (`0x0F`) = `0xB1` (shared with LPS33HW) |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
