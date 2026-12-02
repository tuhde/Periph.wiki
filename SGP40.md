# SGP40 — Indoor Air Quality Sensor for VOC Measurements

**Manufacturer:** Sensirion  
**Category:** `gas`  
**Transports:** I²C  
**Datasheet:** `datasheets/gas/sgp40.pdf`  
**Spec:** `specs/gas/sgp40.md`

MOx VOC sensor with temperature-controlled hotplate; raw signal in ticks (log of the resistance) with optional humidity compensation, VOC Index via Sensirion's Gas Index Algorithm.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x59` (fixed, ≤ 400 kHz) |
| Supply | 1.7–3.6 V (VDD and VDDH together), 2.6 mA at 3.3 V |
| Raw signal | `SRAW_VOC` 0–65535 ticks, 25 ms measurement |
| VOC Index | 1–500 (algorithm, 1 sample/s) |
| Warm-up | < 60 s for VOC events, < 1 h for full specification |
| Data | 16-bit words with CRC-8; commands without CRC |

## Quick start (Python)

```python
import time
from periph.connection.i2c_auto import I2CConnection
from periph.chips.gas.sgp40 import SGP40Full

sensor = SGP40Full(I2CConnection(0x59, bus=1))   # reads the serial number (presence check)
sensor.set_compensation(50, 25)                  # %RH, °C; defaults are 50 %RH / 25 °C
while True:
    print(sensor.read())                         # {'voc_raw': 30000, 'voc_index': 0} during the 45 s blackout
    time.sleep(1)                                # the caller owns the 1 Hz cadence
```

## Driver notes

- **Minimal** reads the serial number at init (presence check); `read` sends `Measure_raw` with default compensation, waits 30 ms, runs the Gas Index Algorithm and returns `{voc_raw, voc_index}`. Call it once per second — the algorithm assumes that cadence. The VOC Index is 0 during the first 45 s blackout, then 1–500 (about 100 in clean air).
- **Full** adds `read_raw` (optionally with humidity and temperature), `read_voc_index`, `set_compensation` (Go, C++, Rust, JVM also `clear_compensation`), `reset_algorithm`, `self_test` (320 ms), `heater_off`, `serial_number`, `soft_reset`, `read_word` and `write_command`.
- Compensation ticks: `RH = round(rh·65535/100)`, `T = round((t+45)·65535/175)`, clamped to 16 bits.
- Every response word is CRC-8 checked (poly `0x31`, init `0xFF`); commands carry no CRC, command parameters do.
- The Gas Index Algorithm is a port of Sensirion's gas-index-algorithm 3.2.0 (BSD 3-Clause, VOC variant, default tuning); licence text is in each driver header. Python, JS, Go and JVM use doubles, C++ and Rust floats. It has not been diffed against the C reference output.
- `soft_reset` is an I²C general call (`0x06` to address `0x00`) that resets **every** device on the bus that honours it. Python takes a second connection bound to `0x00`; the demos only call it when the bus is dedicated.
- **Node-RED:** node `sgp40` (config node `sgp40-device`) measures on each message and returns `{voc_raw, voc_index}`.
- **Sigrok:** decoder `sgp40` annotates commands, RH/T parameters, raw VOC, self-test and serial; it warns on CRC errors, a stray command CRC byte, early reads, rereads and measurements closer than 0.5 s.
- Not yet tested on hardware; the UIFlow 2 `.m5b2` still needs an import test in the UiFlow 2 IDE.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
