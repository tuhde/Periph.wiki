# SPS30 — Particulate Matter Sensor

**Manufacturer:** Sensirion  
**Category:** `gas`  
**Transports:** I²C (UART)  
**Datasheet:** `datasheets/gas/sps30.pdf`  
**Spec:** `specs/gas/sps30.md`

Laser-scattering PM sensor with fan: mass concentration PM1/2.5/4/10, five number-concentration bins and typical particle size as float32 values, auto fan cleaning.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x69` (fixed, ≤ 100 kHz, `SEL` to GND) |
| Supply | 4.5–5.5 V, 60 mA in measurement |
| Mass range | 0–1000 µg/m³ |
| Sampling | 1 s, start-up < 8 s |
| Cleaning | Fan cleaning 10 s, default every 7 days |

## Quick start (Python)

```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.gas.sps30 import SPS30Full

sensor = SPS30Full(I2CConnection(0x69, bus=1))   # reads the article code, starts the measurement (fan on)
while True:
    print(sensor.read())                         # waits for the next sample: {'pm1_0': ..., 'pm2_5': ..., 'pm4_0': ..., 'pm10': ...} µg/m³
```

## Driver notes

- **Minimal** reads the article code at init (presence check) and starts the measurement (`0x0010`, argument `0x03 0x00`); the first valid values come after < 8 s. `read` polls the data-ready flag immediately and then every 100 ms (up to 4 s in total), reads the 60-byte block and returns the four mass concentrations in µg/m³. The auto-cleaning interval is left at the stored value.
- **Full** adds `read_all` (all ten values: mass, number concentrations `nc0_5`…`nc10` in 1/cm³, `typical_size_um`), `read_number_concentration`, `data_ready`, `start`, `stop`, `set_cleaning_interval` / `get_cleaning_interval`, `start_fan_cleaning` (blocks 10 s), `article_code`, `serial_number`, `reset` (100 ms), `read_word` and `write_command`.
- The number-concentration bins are cumulative from 0.3 µm, so they never decrease from `nc0_5` to `nc10`.
- Every word is CRC-8 checked (poly `0x31`, init `0xFF`); one bad CRC rejects the whole 60-byte read. Commands wait 20 ms.
- `set_cleaning_interval` writes **non-volatile** memory — call it rarely; a read returns the old value until the next start or reset. The interval timer restarts on power loss, so call `start_fan_cleaning` at least weekly if the module is power-cycled daily.
- Call `stop` when idle: measurement mode runs the fan (60 mA) and wears it.
- Based on the preliminary datasheet version 0.9; the `SEL` pin must be tied to GND before power-up for I²C. `0x69` is shared with other chips (e.g. gyroscopes with the address pin high) — the article code confirms presence.
- **Node-RED:** node `sps30` (config node `sps30-device`, optional cleaning interval written only when it differs) returns all ten values on each message and stops the measurement on close.
- **Sigrok:** decoder `sps30` annotates every pointer, the start argument, data-ready flag, the ten measured values, cleaning interval, article code and serial number; it warns on CRC errors, measured-value reads closer than 1 s, fan cleaning while stopped and over-long reads.
- Not yet tested on hardware; the UIFlow 2 `.m5b2` still needs an import test in the UiFlow 2 IDE.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
