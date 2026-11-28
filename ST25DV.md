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
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Quick start (Python)

```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.rfid.st25dv import ST25DVFull, ST25DVSource

user = I2CConnection(0x53, reg_bytes=2)     # user memory, dynamic registers, mailbox
system = I2CConnection(0x57, reg_bytes=2)   # system area — the second connection is required
tag = ST25DVFull(user, system)              # reads MEM_SIZE / BLK_SIZE / IC_REF
print(tag.memory_size(), tag.uid().hex())   # 2048, e00226...
tag.write(0x0100, b'Hello NFC')
print(tag.read(0x0100, 9))
tag.write_ndef(bytes([0xD1, 0x01, 0x0C, 0x54, 0x02]) + b'enHello NFC')   # text record a phone reads
tag.present_password(bytes(8))              # factory password opens the session for system writes
tag.enable_interrupt(ST25DVSource.FIELD_RISING)
tag.on_interrupt(lambda s: print('GPO', hex(s)))   # 10 ms IT_STS_Dyn polling without a GPO pin
```

## Driver notes

- Two connections on the same bus, both with 16-bit register addresses: `0x53` and `0x57`. Rust takes one bus plus both addresses (`St25dvFull::new(i2c, delay, 0x53, 0x57)`) and owns a `DelayNs` provider.
- Reads and writes are split into 16-byte-aligned transfers (never crossing a 256-byte page or an area border; fits the Arduino Wire buffer). Every EEPROM write is ACK-polled (50 ms timeout); reads are retried 3 times, 5 ms apart, while an RF reader holds the chip.
- Bits 0–6 of `GPO_CTRL_Dyn` are read-only over I²C: `enable_interrupt` / `disable_interrupt` write the static `GPO` register (needs an open password session) and map the `IT_STS_Dyn` source bits onto the `GPO` enable bits; `set_gpo_runtime` only switches `GPO_EN`.
- `uid()` is most significant byte first (`E0 02 …`). `set_area_protection(area, rf, i2c)` takes the raw `RFAnSS` nibble and the 2-bit `I2CSS` level.
- `write_ndef` writes a Type 5 CC (4-byte `E1 40 <MLEN> 01` up to 2 KiB, 8-byte `E2 …` above) and one NDEF TLV; `read_ndef` returns the first NDEF TLV message.
- `mailbox_write` sends the whole message in one transaction and raises when the mailbox is disabled or holds a message; on AVR Arduino boards the Wire buffer limits it to 30 bytes.
- C++ and Rust need `init()`, Node.js `await init()`; Python, Go and the JVM read the identification in the constructor. Without a GPO pin, Python, Node.js, JVM and Go poll for `on_interrupt`; C++ subscribes only with a pin, Rust exposes only `poll_interrupt`.
- Not verified on hardware: the password, area and mailbox flows. The UIFlow 2 `.m5b2` was generated from the wrapper, not built in the Block Designer.
- Node-RED: `st25dv` + `st25dv-device` nodes (bus, memory and system address); payload `{address, length}` reads, `{address, data}` writes, `{ndef}` writes and reads back an NDEF message.
