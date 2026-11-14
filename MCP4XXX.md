# MCP4XXX (MCP453X / 454X / 455X / 456X / 463X / 464X / 465X / 466X)

**Manufacturer:** Microchip Technology
**Category:** ADC / DAC (digital potentiometer / rheostat)
**Transports:** I²C
**Datasheets:** `datasheets/adc_dac/mcp4xxx.pdf` (volatile parts, DS22096B), `datasheets/adc_dac/mcp4xxx_nv.pdf` (non-volatile parts, DS22107B)
**Spec:** `specs/adc_dac/mcp4xxx.md`

## Overview

Family of sixteen digital potentiometers (X1) and rheostats (X2) with I²C (100 kHz / 400 kHz / 3.4 MHz): 7-bit (129 steps) or 8-bit (257 steps) resistor networks, one or two networks, RAB 5 / 10 / 50 / 100 kΩ (ordered), wiper resistance ≈ 75 Ω. Commands for wiper read / write and **increment / decrement**, a TCON register to disconnect terminals (shutdown), and an optional General Call for synchronous updates. The **volatile** parts (453X / 455X / 463X / 465X) power up at mid-scale; the **non-volatile** parts (454X / 456X / 464X / 466X) keep the power-up wiper in EEPROM and add ten general-purpose EEPROM registers, a STATUS register, **WiperLock** and EEPROM write protect (changed with high-voltage commands). One driver (selected by a `part` argument) serves all sixteen parts.

## Variants

| Part | Networks | Type | Resolution | Memory | Addresses (7-bit) | Address pins |
|------|----------|------|------------|--------|-------------------|--------------|
| MCP4531 | 1 | Potentiometer | 7-bit | RAM | `0x2E`–`0x2F` | A0 |
| MCP4532 | 1 | Rheostat | 7-bit | RAM | `0x58`–`0x5B` | A1, A0 |
| MCP4551 | 1 | Potentiometer | 8-bit | RAM | `0x2E`–`0x2F` | A0 |
| MCP4552 | 1 | Rheostat | 8-bit | RAM | `0x58`–`0x5B` | A1, A0 |
| MCP4631 | 2 | Potentiometer | 7-bit | RAM | `0x28`–`0x2F` | A2, A1, A0 |
| MCP4632 | 2 | Rheostat | 7-bit | RAM | `0x58`–`0x5B` | A1, A0 |
| MCP4651 | 2 | Potentiometer | 8-bit | RAM | `0x28`–`0x2F` | A2, A1, A0 |
| MCP4652 | 2 | Rheostat | 8-bit | RAM | `0x58`–`0x5B` | A1, A0 |
| MCP4541 | 1 | Potentiometer | 7-bit | EEPROM | `0x2E`–`0x2F` | A0 |
| MCP4542 | 1 | Rheostat | 7-bit | EEPROM | `0x58`–`0x5B` | A1, A0 |
| MCP4561 | 1 | Potentiometer | 8-bit | EEPROM | `0x2E`–`0x2F` | A0 |
| MCP4562 | 1 | Rheostat | 8-bit | EEPROM | `0x58`–`0x5B` | A1, A0 |
| MCP4641 | 2 | Potentiometer | 7-bit | EEPROM | `0x28`–`0x2F` | A2, A1, A0 (+ WP pin) |
| MCP4642 | 2 | Rheostat | 7-bit | EEPROM | `0x58`–`0x5B` | A1, A0 |
| MCP4661 | 2 | Potentiometer | 8-bit | EEPROM | `0x28`–`0x2F` | A2, A1, A0 (+ WP pin) |
| MCP4662 | 2 | Rheostat | 8-bit | EEPROM | `0x58`–`0x5B` | A1, A0 |

A0 shares a pin with the high-voltage-command input and is latched at power-up. No identity register, so discovery cannot confirm the chip or the part; a one-byte write is a command (increment / decrement move the wiper), so all entries are write-sensitive.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Resolution | 7-bit (128 resistors) or 8-bit (256 resistors) |
| End-to-end resistance | 5 / 10 / 50 / 100 kΩ (±20 %) |
| Wiper resistance | 75 Ω typical (160 Ω max at 5.5 V) |
| Power-up wiper | mid-scale (volatile parts) / EEPROM value (NV parts) |
| EEPROM (NV parts) | write cycle 5 ms typ / 10 ms max, 1 000 000 cycles, 10 general-purpose 9-bit registers |
| Supply | volatile 1.8–5.5 V, NV 2.7–5.5 V (operation from 1.8 V) |
| Terminal current | ≤ 2.5 mA |
| Interface | I²C ≤ 400 kHz (HS mode 3.4 MHz not used) |

## Sensible defaults

`part` = `"MCP4532"`, RAB = 10 kΩ, RW = 75 Ω; the wipers stay at their power-up value until written; all terminals connected; Minimal never touches the EEPROM.

## Minimal vs Full

- **Minimal** — `set_wiper(code, channel)`, `get_wiper(channel)`, `set_resistance(ohms, channel)`, `get_resistance(channel)` (volatile wiper only).
- **Full** — adds ratio helpers, W–A resistance (potentiometer parts), `set_both` (dual), `increment` / `decrement` (one continuous transaction), `shutdown` / `resume`, `set_terminals`, `get_tcon`, `set_general_call`, `reset`, raw register access, `set_rab` and, on the non-volatile parts, `read_status`, `wait_ready`, `get_nv_wiper` / `set_nv_wiper` / `store_wiper`, `read_data` / `write_data`, `is_wiper_locked`, `is_write_protected`, and (with a high-voltage control pin) `set_wiper_lock` / `set_write_protect`.

## Notes

- Command byte = address << 4 | operation << 2 | D8; reads return two bytes.
- An invalid command (e.g. wiper 1 on a single part, EEPROM addresses on a volatile part, continuous writes to EEPROM) is NACKed and the chip ignores everything until the next START — the driver validates first.
- EEPROM writes start at the STOP and take ≤ 10 ms; poll `STATUS.EEWA` instead of sleeping.
- WiperLock and write protect change only with a high-voltage command (`HVC/A0` at 8.5–12.5 V, external circuit); the library drives an optional control pin.
- TCON is volatile on every part: restore shutdown / terminal state after each power-up.
- The General Call (address `0x00`) is enabled at power-up (`GCEN` = 1).

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
