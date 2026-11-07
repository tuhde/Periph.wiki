# MCP4XXX (MCP4531 / 4532 / 4551 / 4552 / 4631 / 4632 / 4651 / 4652)

**Manufacturer:** Microchip Technology
**Category:** ADC / DAC (digital potentiometer / rheostat)
**Transports:** I²C
**Datasheet:** `datasheets/adc_dac/mcp4xxx.pdf` (MCP453X/455X/463X/465X, DS22096B)
**Spec:** `specs/adc_dac/mcp4xxx.md`

## Overview

Family of eight **volatile** digital potentiometers (X1) and rheostats (X2) with I²C (100 kHz / 400 kHz / 3.4 MHz): 7-bit (129 steps) or 8-bit (257 steps) resistor networks, one or two networks, RAB 5 / 10 / 50 / 100 kΩ (ordered), wiper resistance ≈ 75 Ω, power-up at mid-scale. Commands for wiper read / write and **increment / decrement**, a TCON register to disconnect terminals (shutdown), and an optional General Call for synchronous updates. One driver (selected by a `part` argument) serves all eight parts. The non-volatile siblings (MCP4541 … MCP4662) are documented in a separate datasheet and not covered yet.

## Variants

| Part | Networks | Type | Resolution | Addresses (7-bit) | Address pins |
|------|----------|------|------------|-------------------|--------------|
| MCP4531 | 1 | Potentiometer | 7-bit | `0x2E`–`0x2F` | A0 |
| MCP4532 | 1 | Rheostat | 7-bit | `0x58`–`0x5B` | A1, A0 |
| MCP4551 | 1 | Potentiometer | 8-bit | `0x2E`–`0x2F` | A0 |
| MCP4552 | 1 | Rheostat | 8-bit | `0x58`–`0x5B` | A1, A0 |
| MCP4631 | 2 | Potentiometer | 7-bit | `0x28`–`0x2F` | A2, A1, A0 |
| MCP4632 | 2 | Rheostat | 7-bit | `0x58`–`0x5B` | A1, A0 |
| MCP4651 | 2 | Potentiometer | 8-bit | `0x28`–`0x2F` | A2, A1, A0 |
| MCP4652 | 2 | Rheostat | 8-bit | `0x58`–`0x5B` | A1, A0 |

A0 shares a pin with the high-voltage-command input and is latched at power-up. No identity register, so discovery cannot confirm the chip or the part; a one-byte write is a command (increment / decrement move the wiper), so all entries are write-sensitive.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Resolution | 7-bit (128 resistors) or 8-bit (256 resistors) |
| End-to-end resistance | 5 / 10 / 50 / 100 kΩ (±20 %) |
| Wiper resistance | 75 Ω typical (160 Ω max at 5.5 V) |
| Power-up wiper | mid-scale, volatile |
| Supply | 1.8–5.5 V (2.7 V for specified analog performance) |
| Terminal current | ≤ 2.5 mA |
| Interface | I²C ≤ 400 kHz (HS mode 3.4 MHz not used) |

## Sensible defaults

`part` = `"MCP4532"`, RAB = 10 kΩ, RW = 75 Ω; the wipers stay at their power-up mid-scale until written; all terminals connected.

## Minimal vs Full

- **Minimal** — `set_wiper(code, channel)`, `get_wiper(channel)`, `set_resistance(ohms, channel)`, `get_resistance(channel)`.
- **Full** — adds ratio helpers, W–A resistance (potentiometer parts), `set_both` (dual), `increment` / `decrement` (one continuous transaction), `shutdown` / `resume`, `set_terminals`, `get_tcon`, `set_general_call`, `reset`, raw register access and `set_rab`.

## Notes

- Command byte = address << 4 | operation << 2 | D8; reads return two bytes.
- An invalid command (e.g. wiper 1 on a single part) is NACKed and the chip ignores everything until the next START — the driver validates `channel` first.
- The General Call (address `0x00`) is enabled at power-up (`GCEN` = 1).
- Volatile: the wipers are mid-scale after every power cycle.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
