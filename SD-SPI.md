# SD card (SPI mode)

**Manufacturer:** SD Association (generic SD / SDHC / SDXC / microSD)
**Category:** Memory (block storage)
**Transports:** SPI
**Datasheet:** `datasheets/memory/sd_spi.pdf` (SD Physical Layer Specification)
**Spec:** `specs/memory/sd_spi.md`

## Overview

Any SD card can be driven over a plain SPI bus by holding CS low while sending CMD0 after power-up. The driver implements the SPI-mode command subset (CMD0/8/9/10/12/16/17/18/24/25/32/33/38/55/58/59, ACMD23/41), SDSC vs SDHC/SDXC addressing, CSD/CID parsing, CRC7 on commands and optional CRC16 on data blocks. The Full class implements the common `BlockDevice` contract (`specs/feature_block_device.md`) so FAT / LittleFS adapters can sit on top; Periph itself provides no filesystem.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| SPI mode | Mode 0, MSB first, CS active low |
| Clock | ≤ 400 kHz during init, then up to 25 MHz (default 12 MHz) |
| Block size | 512 bytes (no erase needed) |
| Supply | 3.3 V only (not 5 V tolerant) |
| Capacity | from the CSD register (SDSC, SDHC, SDXC) |

## Wiring

CS (DAT3), SCK (CLK), MOSI (CMD), MISO (DAT0), 3.3 V, GND. Add a weak pull-up (~50 kΩ) on MISO. DAT1/DAT2 stay unconnected. Card-detect is an optional `InputPin`.

The SPI connection must support the optional extensions `idle_clocks`, `set_speed` and `select`/`deselect` (`specs/transport_spi.md`) and must clock `0xFF` on MOSI while reading.

## Minimal vs Full

- **Minimal** — init in the constructor, `read_block`, `write_block`, `block_count`.
- **Full** — adds multi-block `read` / `write` (CMD18/CMD25), `erase`, `sync`, `info`, `cid`, `csd`, `ocr`, `set_crc`, `set_speed`, `is_present`; implements `BlockDevice`.

## Quick start

**C++ (STM32Cube, NUCLEO-F411RE)**
```cpp
SPIConnectionSTM32Cube connection(&hspi1, GPIOB, GPIO_PIN_10);   // SPI1 at <= 400 kHz before init
SDSPIFull::Options opt = SDSPIFull::defaults();
opt.now_ms = HAL_GetTick;
SDSPIFull sd(connection, opt);
if (sd.status() == BlockError::Ok) {
    uint8_t block[512];
    sd.read(0, block, 1);
}
```

## Notes

- Tested on a 2 GB SDSC (v2, byte-addressed) card on a NUCLEO-F411RE with CS on PB10.
- Byte-addressed (SDSC) and block-addressed (SDHC/SDXC) cards are handled transparently.
- The test and complete examples only touch the last blocks of the card and restore them; the minimal example is read-only.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | STM32Cube only (so far) | — | — | — | — | — | — |
