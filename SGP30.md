# SGP30 — Gas Sensor (TVOC, CO₂eq)

**Manufacturer:** Sensirion  
**Category:** `gas`  
**Transports:** I²C  
**Datasheet:** `datasheets/gas/sgp30.pdf`  
**Spec:** `specs/gas/sgp30.md`

Multi-pixel MOx sensor with on-chip air-quality algorithm: TVOC and CO₂eq every second, baseline read/restore and humidity compensation, raw H₂/ethanol signals.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x58` (fixed, ≤ 400 kHz) |
| Supply | 1.62–1.98 V (1.8 V part) |
| Output | TVOC 0–60000 ppb, CO₂eq 400–60000 ppm |
| Cadence | `Measure_air_quality` every 1 s; 15 s initialisation |
| Data | 16-bit words with CRC-8 |

## Quick start (Python)

```python
import time
from periph.connection.i2c_auto import I2CConnection
from periph.chips.gas.sgp30 import SGP30Full

sensor = SGP30Full(I2CConnection(0x58, bus=1))   # reads serial ID, sends Init_air_quality
sensor.set_humidity_from_rh(50, 25)             # %RH, °C → sends g/m³ (returns 11.5)
while True:
    print(sensor.read())                        # {'co2eq_ppm': 400, 'tvoc_ppb': 0} for the first 15 s
    time.sleep(1)                               # the caller owns the 1 Hz cadence
```

## Driver notes

- **Minimal** reads the 48-bit serial ID at init (presence check) and sends `Init_air_quality`; `read` sends `Measure_air_quality`, waits 12 ms and returns `{co2eq_ppm, tvoc_ppb}`. The driver never sleeps between measurements — call `read` once per second, or the algorithm drifts.
- **Full** adds `read_co2eq`/`read_tvoc`, `read_raw` (H₂, ethanol), `get_baseline`/`set_baseline`, `set_humidity` (g/m³, 0 = off, up to 255.996), `set_humidity_from_rh` (Magnus formula), `init_air_quality`, `self_test` (220 ms; it disturbs the algorithm, so call `init_air_quality` afterwards), `feature_set`, `serial_id`, `soft_reset`, `read_word` and `write_command` (the driver appends the CRC to each data word).
- Every response word is CRC-8 checked (poly `0x31`, init `0xFF`); a CRC error or short read raises without returning partial values.
- `get_baseline` returns `(co2eq, tvoc)` and `set_baseline(co2eq, tvoc)` takes the same order — the driver hides the chip's swapped `(TVOC, CO₂eq)` write order. Restore a baseline right after `init_air_quality`; how often to store it and how old it may be is up to the application.
- `soft_reset` is an I²C general call (`0x06` to address `0x00`) that resets **every** device on the bus that honours it. It takes a second connection bound to `0x00` (Rust: `soft_reset()` addresses `0x00` itself), waits 1 ms and re-runs `Init_air_quality`. The demos only call it when `DEDICATED_BUS` is set.
- **Node-RED:** `periph-sgp30` measures on each message and returns `{co2eq_ppm, tvoc_ppb}`; `msg.humidity_g_m3` sets humidity compensation. The config node can store the baseline hourly and restore it at deploy (needs a persistent context store to survive a restart).
- **Sigrok:** decoder `sgp30` decodes every command, humidity, baselines, measurements, raw signals, feature set and serial ID; it warns on CRC errors, a measurement interval outside 0.8–1.2 s, early reads, `Set_baseline` before `Init_air_quality` and `Measure_test` after it.
- Not yet tested on hardware; the UIFlow 2 `.m5b2` still needs an import test in the UiFlow 2 IDE.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
