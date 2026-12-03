# LM75B — Digital Temperature Sensor and Thermal Watchdog

**Manufacturer:** NXP Semiconductors  
**Category:** `temperature`  
**Transports:** I²C  
**Datasheet:** `datasheets/temperature/lm75b.pdf`  
**Spec:** `specs/temperature/lm75b.md`

Digital temperature sensor with an 11-bit (0.125 °C) result, programmable overtemperature shutdown threshold and hysteresis, and an open-drain OS output (comparator or interrupt mode, selectable polarity, fault queue 1/2/4/6). Register-compatible with the LM75.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C addresses | `0x48`–`0x4F` (A0–A2) |
| I²C max clock | 400 kHz |
| Resolution | 11-bit, 0.125 °C; limits 9-bit, 0.5 °C |
| Accuracy | ±2 °C (−25…+100 °C), ±3 °C (−55…+125 °C) |
| Conversion period | 100 ms (10 ms active) |
| Supply | 2.8–5.5 V; 0.2 µA shutdown |
| Defaults | Tos 80 °C, Thyst 75 °C, comparator mode, OS active low |

## Registers

`0x00` Temp (R), `0x01` Conf (R/W), `0x02` Thyst (R/W), `0x03` Tos (R/W).

## Quick start (Python)

```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.temperature.lm75b import LM75BMinimal

sensor = LM75BMinimal(I2CConnection(0x48, bus=1))   # no bus access; power-on defaults already measure
print(sensor.read_temperature())                    # °C, 0.125 °C resolution
```

## Driver notes

- **Minimal** makes no bus access at init: the power-on default (normal mode, one conversion every 100 ms) already serves the primary use case. `read_temperature` decodes the 11-bit `Temp` value (0.125 °C per LSB).
- **Full** adds `read_raw`, `read_config` / `write_config`, `set_tos` / `get_tos`, `set_thyst` / `get_thyst`, `set_fault_queue` (1, 2, 4 or 6; other counts are rejected without bus access), `set_os_polarity`, `set_os_mode`, `shutdown`, `wake`, `is_shutdown`, `poll_interrupt`, `on_interrupt` / `off_interrupt`.
- Full reads `Conf` once into a shadow copy (in the constructor; in Node.js and C++ in `init()`, or lazily on the first change). Every setter writes from the shadow, so it costs one bus write; `read_config` refreshes it. `write_config` forces the reserved bits 7:5 to 0.
- `Tos` / `Thyst` are rounded half away from zero to 0.5 °C and clamped to −55…+125 °C.
- `poll_interrupt` reads `Temp` (which releases an interrupt-mode OS output), then `Tos` and `Thyst`; its model is active above `Tos` and inactive again at or below `Thyst`. The fault queue is not modelled. `on_interrupt` uses the OS pin when wired (edge direction from `OS_POL`), otherwise a 1 s poll. Rust has no callback API.
- **Node-RED:** node `lm75b` (config node `lm75b-device`, bus and address only, writes nothing) returns `{ temperature_c }` on each message.
- **Sigrok:** decoder `lm75b` (addresses 0x48–0x4F) annotates pointer writes, `Temp` (0.125 °C), `Tos` / `Thyst` (0.5 °C) and the `Conf` fields; it warns on pointers above 0x03, writes to `Temp`, reserved `Conf` bits and 1-byte reads. No conformance checks (no bus-observable timing bound).
- Not yet tested on hardware; the UIFlow 2 `.m5b2` still needs an import test in the UiFlow 2 IDE.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
