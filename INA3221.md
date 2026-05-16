# INA3221 — 26V three-channel power monitor

**Manufacturer:** Texas Instruments  
**Category:** `power`  
**Transports:** I²C, SMBus  
**Datasheet:** `datasheets/power/ina3221.pdf`  
**Spec:** `specs/power/ina3221.md`

Three-channel, 13-bit shunt and bus voltage monitor. Each channel is independent with its own critical/warning alert thresholds. Shunt-voltage summation across channels, power-valid monitoring, and programmable averaging/conversion times. Does not have a Calibration register — current is computed in software from shunt voltage and user-supplied resistance. Three-channel sibling of the INA226.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Channels | 3 independent |
| Bus voltage range | 0–26 V per channel |
| Shunt voltage range | ±163.8 mV (40 µV LSB) |
| Bus voltage resolution | 8 mV LSB |
| I²C addresses | `0x40`–`0x43` (A0 pin: GND/VS/SDA/SCL) |
| Supply voltage | 2.7–5.5 V |

## Address table

| A0 | Address |
|----|---------|
| GND | `0x40` |
| VS | `0x41` |
| SDA | `0x42` |
| SCL | `0x43` |

## Alert outputs

| Pin | Function |
|-----|----------|
| CRIT | Per-channel critical threshold exceeded |
| WARN | Per-channel warning threshold exceeded |
| PV | Power-valid: all channels within range |
| TC | Timing-control: conversion-ready |

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.transport.i2c_micropython import I2CTransport
from periph.chips.power.ina3221 import Ina3221Minimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
transport = I2CTransport(i2c, 0x40)
sensor = Ina3221Minimal(transport, shunt_ohms=(0.1, 0.1, 0.1))
voltage, current = sensor.channel(1)  # channel 1: V, A
print(voltage, "V")
print(current, "A")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CTransport.h"
#include "Ina3221.h"

Wire.begin(8, 9, 400000);
I2CTransport transport(Wire, 0x40);
float shunts[3] = {0.1f, 0.1f, 0.1f};
Ina3221Minimal sensor(transport, shunts);
sensor.begin();
Serial.println(sensor.busVoltage(1));
Serial.println(sensor.current(1));
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::power::Ina3221Minimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut sensor = Ina3221Minimal::new(dev, 0x40, [0.1, 0.1, 0.1]).unwrap();
let (v, i) = sensor.channel(1).unwrap();
println!("{} V  {} A", v, i);
```

## Platform support

| Python | C++ | Node.js | Node-RED | Rust |
|:------:|:---:|:-------:|:--------:|:----:|
| ✓ | ✓ | ✓ | ✓ | ✓ |
