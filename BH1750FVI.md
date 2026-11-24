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
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Notes

- The chip is command driven (no register pointer): each opcode is its own I²C transaction, including the two-opcode MTreg write; the result is a plain 2-byte read.
- The drivers wait the datasheet maximum measurement time (180 ms in the H modes, 24 ms in L mode, scaled with MTreg / 69) before reading.
- The one-time modes power the chip down by itself; `reset` powers on first because the chip ignores it in power-down.
- MTreg has no read-back; the driver caches the last written value (69 after `init`).
- `0x5C` is shared with the LPS22HB / LPS33HW; probe the BH1750 only in active mode (every written byte is an opcode).

## Quick start

The Minimal driver's `init()` powers the chip on; each `read()` runs one one-time H-resolution measurement (1 lx, about 180 ms) and returns the illuminance in lux. The Full driver adds raw counts, the H2 and L modes, continuous mode, power-down/power-on, reset, the measurement-time register and a sensitivity factor (0.45–3.68). Hardware testing is pending.

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.light.bh1750 import BH1750Minimal
import time

connection = I2CConnection(0x23)         # Create I²C connection, (addr=0x23) → Connection
sensor = BH1750Minimal(connection)       # Create BH1750 driver, (connection) → None
sensor.init()                            # Power on, () → None

while True:
    print('%.1f lx' % sensor.read())     # Measure illuminance, () → float lx
    time.sleep(1)
```

**Node.js**
```js
const { BH1750Minimal } = require('periph/src/chips/light/bh1750');
// connection: an I²C connection bound to 0x23
const sensor = new BH1750Minimal(connection);
await sensor.init();                     // () → void
const lux = await sensor.read();         // () → number lx
```

**Full driver (Python)**
```python
sensor = BH1750Full(connection)
sensor.init()
print(sensor.measure_once(BH1750Full.MODE_H2))   # 0.5 lx steps
sensor.set_sensitivity(2.0)                      # MTreg 138, twice the sensitivity
sensor.start_continuous(BH1750Full.MODE_H)
print(sensor.read_continuous())
```

Node-RED: `bh1750` + `bh1750-device` nodes in `node-red-contrib-periph-light` (output `msg.payload.lux`). Examples for every language are in `<lang>/examples/.../light/bh1750/{minimal,complete,demo}`.
