# ST25DV — Dynamic NFC tag

**Manufacturer:** STMicroelectronics  
**Category:** `rfid`  
**Transports:** I²C (+ RF)  
**Datasheet:** `datasheets/rfid/st25dv.pdf`  
**Spec:** `specs/rfid/st25dv.md`

Dynamic NFC Type 5 tag IC with 4/16/64 Kbit EEPROM, I²C, mailbox and GPO (ST25DV04K/16K/64K).

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C addresses | `0x53` (user memory, dynamic registers, mailbox) and `0x57` (system area) |
| Supply | 1.8–5.5 V, I²C up to 1 MHz |
| Memory | 512 B / 2 KiB / 8 KiB, up to 4 protected areas, 256-byte pages |
| Registers | 16-bit addresses; dynamic `0x2000`–`0x2007`, mailbox `0x2008`–`0x2107` |
| ID | `IC_REF` `0x0017` = `0x24` / `0x26` (at `0x57`) |
| Security | 64-bit I²C password (present at `0x0900`) |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
