# LIS3DH

**Manufacturer:** STMicroelectronics
**Category:** Accelerometer
**Transports:** I²C
**Datasheet:** `datasheets/accelerometer/lis3dh.pdf`
**Spec:** `specs/accelerometer/lis3dh.md`

## Overview

The LIS3DH is an ultra-low-power three-axis "nano" MEMS accelerometer with four full-scale ranges (±2 to ±16 *g*), three resolution/power modes (8-bit low-power, 10-bit normal, 12-bit high-resolution) and output data rates from 1 Hz to 5.376 kHz. It adds a 32-level FIFO, a high-pass filter, two programmable inertial interrupt generators (wake-up, free-fall, 6D/4D orientation), single/double-click detection, a sleep-to-wake activity function, a self-test, and an auxiliary 3-channel ADC with a relative temperature sensor.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Measurement ranges | ±2, ±4, ±8, ±16 g |
| Resolution | 12-bit high-resolution (1 mg/LSB at ±2 g), 10-bit normal, 8-bit low-power |
| Data rate | 1, 10, 25, 50, 100, 200, 400, 1344 (normal/HR), 1620 and 5376 (low-power) Hz |
| FIFO | 32 levels; bypass / FIFO / stream / stream-to-FIFO |
| Temperature | Relative only, 8-bit, 1 digit/°C (via aux ADC channel 3) |
| Aux ADC | 3 channels, 10-bit, input range 1200 mV ± 400 mV |
| Supply voltage | 1.71–3.6 V (VDD_IO independent) |
| Current draw | 2 µA at 1 Hz; 11 µA at 50 Hz (normal); 0.5 µA power-down |
| Interrupts | INT1 and INT2 (push-pull, polarity selectable): data-ready, FIFO watermark/overrun, two inertial generators, click, activity |

## Address table

| Address | Condition |
|---------|-----------|
| `0x18` | SA0 = GND |
| `0x19` | SA0 = VDD_IO |

CS must be tied to VDD_IO for I²C. Identity: register `0x0F` = `0x33`. Multi-byte reads set bit 7 of the sub-address (auto-increment).

## Sensible defaults

±2 *g* range, 100 Hz data rate, high-resolution (12-bit) mode, all axes on, block data update on, FIFO bypassed, all interrupt routing cleared.

## Minimal vs Full

- **Minimal** — defaults above. `read()` returns x, y, z in *g*.
- **Full** — adds range / data rate / mode / axis selection, high-pass filter, FIFO, two inertial interrupt generators (threshold, free-fall, 6D/4D orientation), click detection, activity (sleep-to-wake), INT1/INT2 routing and polarity, relative temperature, aux ADC, self-test, memory reboot and SDO pull-up control.

## Quick start

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.accelerometer.lis3dh import LIS3DHMinimal

i2c = I2C(0, scl=Pin(22), sda=Pin(21))
accel = LIS3DHMinimal(I2CConnection(i2c, 0x18))
x, y, z = accel.read()
print(f"x={x:.3f} y={y:.3f} z={z:.3f} g")
```

**Go**
```go
connection, _ := connection.NewI2CConnection(1, 0x18)
accel, _ := accelerometer.NewLIS3DHMinimal(connection)
x, y, z, _ := accel.Read()
fmt.Printf("x=%.3f y=%.3f z=%.3f g\n", x, y, z)
```

*(Quick-start snippets for the other platforms will be added when the drivers land; follow the ADXL345 page for the connection pattern.)*

## Notes

- Output is left-justified 16-bit: sign-extend the register pair, then shift right by 4 / 6 / 8 for 12 / 10 / 8-bit modes. At ±16 *g* high-resolution the sensitivity is 12 mg/LSB, not 8.
- There is no soft reset; `init` writes the control registers to known values.
- `CTRL_REG0` bit 4 must stay 1 — only the SDO pull-up bit may change.
- Temperature is relative (no absolute reference in the datasheet).
- SPI (mode 3, up to 10 MHz) is supported by the chip but not yet by this driver.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
