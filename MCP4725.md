# MCP4725 — 12-bit DAC with EEPROM

**Manufacturer:** Microchip  
**Category:** `adc_dac`  
**Transports:** I²C  
**Datasheet:** `datasheets/adc_dac/mcp4725.pdf`  
**Spec:** `specs/adc_dac/mcp4725.md`

Single-channel, 12-bit buffered voltage-output DAC. Rail-to-rail output from 0 V to V_DD. On-chip EEPROM stores the power-up output level — the DAC resumes from its last saved value on every power-up without any host action. Typical applications: calibration set-points, sensor biasing, closed-loop control.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Resolution | 12-bit (4096 steps) |
| Output range | 0 V to V_DD (rail-to-rail) |
| Output settling time | 6 µs typical |
| EEPROM | Yes — persists power-up value |
| I²C addresses | `0x60`–`0x67` (A2, A1, A0 bits in device code) |
| Supply voltage | 2.7–5.5 V |

## Address table

MCP4725 encodes three address bits in the device code byte. The base address is set at the factory (most common is `0x60`); the LSB is user-selectable via the A0 pin.

| Factory code | A0=0 | A0=1 |
|-------------|------|------|
| 000 | `0x60` | `0x61` |
| 001 | `0x62` | `0x63` |
| 010 | `0x64` | `0x65` |
| 011 | `0x66` | `0x67` |

## EEPROM behaviour

On power-up the EEPROM value is automatically loaded into the DAC register. Writing with `eeprom=True` stores the value persistently. Normal writes update the DAC immediately but do not affect the EEPROM.

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.adc_dac.mcp4725 import Mcp4725Minimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
transport = I2CTransport(i2c, 0x60)
dac = Mcp4725Minimal(transport, vdd=3.3)
dac.set_voltage(1.65)                   # set output to 1.65 V
dac.set_voltage(1.65, eeprom=True)      # persist to EEPROM
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CTransport.h"
#include "Mcp4725.h"

Wire.begin(8, 9, 400000);
I2CTransport transport(Wire, 0x60);
Mcp4725Minimal dac(transport, 3.3f);
dac.begin();
dac.setVoltage(1.65f);
dac.setVoltage(1.65f, /*eeprom=*/true);
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::adc_dac::Mcp4725Minimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut dac = Mcp4725Minimal::new(dev, 0x60, 3.3).unwrap();
dac.set_voltage(1.65, false).unwrap();
dac.set_voltage(1.65, true).unwrap();  // persist to EEPROM
```

## Platform support

| Python | C++ | Node.js | Node-RED | Rust |
|:------:|:---:|:-------:|:--------:|:----:|
| ✓ | ✓ | ✓ | ✓ | ✓ |
