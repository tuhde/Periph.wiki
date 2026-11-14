# MB85RC

**Manufacturer:** Fujitsu Semiconductor (RAMXEED)
**Category:** Memory (FRAM)
**Transports:** I²C
**Datasheet:** `datasheets/memory/mb85rc.pdf` (MB85RC256V)
**Spec:** `specs/memory/mb85rc.md`

## Overview

I²C ferroelectric RAM: non-volatile like EEPROM, but writes happen at bus speed with no write cycle, no pages and no ACK polling, and endurance is ≥ 10¹² cycles per byte. The spec covers the **MB85RC256V** (32 KiB); other family members differ in density and address width and are not covered.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Capacity | 256 Kbit (32,768 × 8) |
| Addressing | 15-bit, two address bytes (high first) |
| Clock | up to 1 MHz (Fm+) |
| Endurance / retention | ≥ 10¹² cycles / 10 years at +85 °C |
| Supply voltage | 2.7–5.5 V |
| Current | ≤ 200 µA at 1 MHz; 27 µA standby (typ.) |
| Write protect | WP pin (H = protected), internally pulled low |

## Address table

| Address | A2 A1 A0 |
|---------|----------|
| `0x50`–`0x57` | `000`–`111` |

The 3-byte Device ID (`0x00A510`) is read via the reserved address `0x7C`, which Linux `i2c-dev` may refuse.

## Minimal vs Full

- **Minimal** — `read_byte`, `write_byte`.
- **Full** — adds chunked sequential `read` / `write`, `fill`, `size` and `read_device_id`.

## Notes

- No page boundaries and no write delay; sequential access wraps from `0x7FFF` to `0x0000` in hardware, so the driver rejects ranges that would wrap.
- Transfers are chunked (default 30 bytes) for bus layers with small buffers (Arduino `Wire`).
- Write-protect behaviour on the bus is undocumented; verify with a read-back.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
