# LSM6DSL

**Manufacturer:** STMicroelectronics
**Category:** IMU (6-axis)
**Transports:** I²C, SPI
**Datasheet:** `datasheets/imu/lsm6dsl.pdf`
**Spec:** `specs/imu/lsm6dsl.md`

## Overview

iNEMO 6-axis inertial module: 3-axis accelerometer, 3-axis gyroscope and a temperature sensor in a 2.5 × 3 mm 14-pin LGA, with a 4 kB FIFO (decimation, watermark, five modes), two interrupt pins and an embedded function block (pedometer / step detector, tilt, significant motion, wake-up, free-fall, single/double tap, 4D/6D orientation, activity/inactivity). The sensor-hub I²C master, magnetometer correction, sensor sync, DEN and wrist tilt are not covered.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Accelerometer | ±2 / ±4 / ±8 / ±16 g, 16-bit (0.061–0.488 mg/LSB), 80–130 µg/√Hz |
| Gyroscope | ±125 / ±250 / ±500 / ±1000 / ±2000 dps, 16-bit (4.375–70 mdps/LSB), 4 mdps/√Hz |
| Temperature | 16-bit, 256 LSB/°C (0 LSB at 25 °C), 52 Hz refresh |
| Output data rate | 12.5 Hz – 6.66 kHz per sensor (accelerometer also 1.6 Hz low power) |
| FIFO | 4 kB, decimation ÷2…÷32, watermark, bypass / FIFO / continuous / trigger modes |
| Supply voltage | VDD 1.71–3.6 V, VDD_IO 1.62–3.6 V |
| Current draw | 0.65 mA (both sensors, 1.6 kHz high performance), 0.29 mA (52 Hz low power), 3 µA (power-down) |
| Interrupts | INT1 / INT2: data ready, FIFO, step, significant motion, wake-up, free-fall, tap, 6D, tilt, inactivity (polarity and push-pull / open-drain selectable) |
| Host interface | I²C ≤ 400 kHz; SPI ≤ 10 MHz (mode 0 or 3, 4-wire or 3-wire) |

## Address table

| Address | Condition |
|---------|-----------|
| `0x6A` | SDO/SA0 = GND |
| `0x6B` | SDO/SA0 = VDD_IO |

The `CS` pin selects the interface: high = I²C, low = SPI. Identity: `WHO_AM_I` (`0x0F`) = `0x6A`.

## Sensible defaults

±2 g / ±250 dps, both sensors 104 Hz in high-performance mode, BDU on, auto-increment on, FIFO bypass, interrupt routes off.

## Minimal vs Full

- **Minimal** — `accel()` (m/s²) and `gyro()` (rad/s).
- **Full** — adds ranges, ODR and power modes, accelerometer and gyroscope filters, `read_all` (accel + gyro + temperature in one burst), timestamp, accelerometer offsets, FIFO, wake-up / free-fall / tap / 6D / inactivity / tilt / significant-motion / pedometer engines, interrupt routing, and accelerometer and gyroscope self-test.

## Notes

- `FS_XL` register coding is ±2 / ±16 / ±4 / ±8 g; the driver exposes a monotonic index.
- Embedded-function registers (pedometer, significant motion) are written in bank A with both sensors powered down; the driver restores the ODRs afterwards.
- Sensor start-up and self-test sequence timings are not given in this datasheet revision and are driver-defined; the spec flags them for hardware verification.
- FIFO size is stated inconsistently (4 kB vs "4096 samples"); the driver uses the 11-bit count and threshold fields.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |
