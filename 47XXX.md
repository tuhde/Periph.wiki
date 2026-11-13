# 47XXX — I²C EERAM (47L04/47C04/47L16/47C16)

**Manufacturer:** Microchip Technology  
**Category:** `memory`  
**Transports:** I²C  
**Datasheet:** `datasheets/memory/47xxx.pdf`  
**Spec:** `specs/memory/47xxx.md`

4/16 Kbit SRAM with EEPROM backup: SRAM speed and unlimited endurance, with automatic Store on power loss (VCAP capacitor), Hardware Store pin, and software Store/Recall commands.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C addresses | SRAM `0x50`/`0x52`/`0x54`/`0x56`; control registers `0x18`/`0x1A`/`0x1C`/`0x1E` |
| Size | 512 B (47X04) / 2048 B (47X16) |
| Supply | 2.7–3.6 V (47L), 4.5–5.5 V (47C) |
| I²C clock | up to 1 MHz |
| Store / Recall | ≤ 8 / 2 ms (47X04), ≤ 25 / 5 ms (47X16) |
| Control registers | STATUS `0x00`, COMMAND `0x55` (`0x33` store, `0xDD` recall) |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
