# BH1750FVI — Ambient light sensor

**Manufacturer:** ROHM Semiconductor  
**Category:** `light`  
**Transports:** I²C  
**Datasheet:** `datasheets/light/bh1750.pdf`  
**Spec:** `specs/light/bh1750.md`

Spectrally human-eye-like ambient light sensor with one-byte opcodes.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x23` (ADDR low) / `0x5C` (ADDR high) |
| Supply | 2.4–3.6 V |
| Output | 16-bit, lux = raw / 1.2 (default MTreg 69) |
| Modes | H 1 lx / H2 0.5 lx (≈ 120 ms), L 4 lx (≈ 16 ms), continuous or one-time |
| Opcodes | `0x00` off, `0x01` on, `0x07` reset, `0x10`/`0x11`/`0x13` continuous, `0x20`/`0x21`/`0x23` one-time |
| Sensitivity | MTreg 31–254 via `0x40`+/`0x60`+ |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
