# Supported Chips

All chips are implemented across Python, C++, Node.js, Node-RED, and Rust. Each has a `*Minimal` class for primary use and a `*Full` class for complete functionality.

---

## BMP180 — Barometric pressure + temperature

**Manufacturer:** Bosch Sensortec  
**Category:** `pressure`  
**Transports:** I²C  
**Datasheet:** `datasheets/pressure/bmp180.pdf`  
**Spec:** `specs/pressure/bmp180.md`

Piezo-resistive pressure sensor, 300–1100 hPa range. Four oversampling modes (ultra-low-power to ultra-high-resolution). 11 factory-calibrated coefficients must be read at startup for temperature and pressure compensation. Successor to BMP085.

### Key parameters

| Parameter | Value |
|-----------|-------|
| Pressure range | 300–1100 hPa |
| Resolution | 0.01 hPa |
| I²C address | `0x77` (fixed) |
| Supply voltage | 1.62–3.6 V |

### Quick start

```python
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.pressure.bmp180 import Bmp180Minimal

transport = I2CTransport(i2c, 0x77)
sensor = Bmp180Minimal(transport)
print(sensor.pressure(), "Pa")
print(sensor.temperature(), "°C")
```

---

## INA219 — 26V power monitor (12-bit)

**Manufacturer:** Texas Instruments  
**Category:** `power`  
**Transports:** I²C, SMBus  
**Datasheet:** `datasheets/power/ina219.pdf`  
**Spec:** `specs/power/ina219.md`

12-bit shunt and bus voltage monitor. Selectable PGA gain (÷1/÷2/÷4/÷8 → ±40/±80/±160/±320 mV full-scale) and bus range (16 V / 32 V). Calibration register converts shunt voltage to current in hardware. Older, lower-resolution sibling of the INA226 — same address scheme and calibration model.

### Key parameters

| Parameter | Value |
|-----------|-------|
| Bus voltage range | 0–26 V (16 V or 32 V mode) |
| Shunt voltage range | ±40 mV to ±320 mV (PGA-dependent) |
| Resolution | 12-bit ADC |
| I²C addresses | `0x40`–`0x4F` (A0, A1 pins) |
| Supply voltage | 3–5.5 V |

### Quick start

```python
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.power.ina219 import Ina219Minimal

transport = I2CTransport(i2c, 0x40)
sensor = Ina219Minimal(transport, shunt_ohms=0.1, max_amps=2.0)
print(sensor.voltage(), "V")
print(sensor.current(), "A")
print(sensor.power(), "W")
```

---

## INA226 — 36V power monitor (16-bit)

**Manufacturer:** Texas Instruments  
**Category:** `power`  
**Transports:** I²C, SMBus  
**Datasheet:** `datasheets/power/ina226.pdf`  
**Spec:** `specs/power/ina226.md`

16-bit shunt and bus voltage monitor, 36 V max. Hardware averaging (1–1024 samples), programmable conversion times, and a flexible alert engine (over/under threshold on shunt, bus, current, or power). Newer, higher-resolution sibling of the INA219.

### Key parameters

| Parameter | Value |
|-----------|-------|
| Bus voltage range | 0–36 V |
| Shunt voltage range | ±81.92 mV (2.5 µV LSB) |
| Bus voltage resolution | 1.25 mV LSB |
| Hardware averaging | 1, 4, 16, 64, 128, 256, 512, 1024 samples |
| I²C addresses | `0x40`–`0x4F` (A0, A1 pins) |
| Supply voltage | 2.7–5.5 V |

### Address table

| A1 | A0 | Address |
|----|----|---------| 
| GND | GND | `0x40` |
| GND | VS | `0x41` |
| GND | SDA | `0x42` |
| GND | SCL | `0x43` |
| VS | GND | `0x44` |
| VS | VS | `0x45` |
| VS | SDA | `0x46` |
| VS | SCL | `0x47` |
| SDA | GND | `0x48` |
| SDA | VS | `0x49` |
| SDA | SDA | `0x4A` |
| SDA | SCL | `0x4B` |
| SCL | GND | `0x4C` |
| SCL | VS | `0x4D` |
| SCL | SDA | `0x4E` |
| SCL | SCL | `0x4F` |

### Quick start

```python
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.power.ina226 import Ina226Minimal

transport = I2CTransport(i2c, 0x40)
sensor = Ina226Minimal(transport, shunt_ohms=0.1, max_amps=2.0)
print(sensor.voltage(), "V")
print(sensor.current(), "A")
print(sensor.power(), "W")
```

---

## INA3221 — 26V three-channel power monitor

**Manufacturer:** Texas Instruments  
**Category:** `power`  
**Transports:** I²C, SMBus  
**Datasheet:** `datasheets/power/ina3221.pdf`  
**Spec:** `specs/power/ina3221.md`

Three-channel, 13-bit shunt and bus voltage monitor. Each channel is independent with its own critical/warning alert thresholds. Shunt-voltage summation across channels, power-valid monitoring, and programmable averaging/conversion times. Does not have a Calibration register — current is computed in software from shunt voltage and user-supplied resistance.

### Key parameters

| Parameter | Value |
|-----------|-------|
| Channels | 3 independent |
| Bus voltage range | 0–26 V per channel |
| Shunt voltage range | ±163.8 mV (40 µV LSB) |
| Bus voltage resolution | 8 mV LSB |
| I²C addresses | `0x40`–`0x43` (A0 pin: GND/VS/SDA/SCL) |
| Supply voltage | 2.7–5.5 V |

### Quick start

```python
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.power.ina3221 import Ina3221Minimal

transport = I2CTransport(i2c, 0x40)
sensor = Ina3221Minimal(transport, shunt_ohms=(0.1, 0.1, 0.1))
v, i = sensor.channel(1)  # channel 1: voltage in V, current in A
```

---

## MCP4725 — 12-bit DAC with EEPROM

**Manufacturer:** Microchip  
**Category:** `adc_dac`  
**Transports:** I²C  
**Datasheet:** `datasheets/adc_dac/mcp4725.pdf`  
**Spec:** `specs/adc_dac/mcp4725.md`

Single-channel, 12-bit buffered voltage-output DAC. Rail-to-rail output from 0 V to V_DD. On-chip EEPROM stores the power-up output level — the DAC resumes from its last saved value without any host action. Typical applications: calibration set-points, sensor biasing, closed-loop control.

### Key parameters

| Parameter | Value |
|-----------|-------|
| Resolution | 12-bit (4096 steps) |
| Output range | 0 V to V_DD |
| EEPROM | Yes (stores power-up value) |
| I²C addresses | `0x60`–`0x67` (A2, A1, A0 bits in device code) |
| Supply voltage | 2.7–5.5 V |

### Quick start

```python
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.adc_dac.mcp4725 import Mcp4725Minimal

transport = I2CTransport(i2c, 0x60)
dac = Mcp4725Minimal(transport, vdd=3.3)
dac.set_voltage(1.65)         # set output to 1.65 V
dac.set_voltage(1.65, eeprom=True)  # persist to EEPROM
```
