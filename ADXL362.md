# ADXL362

**Manufacturer:** Analog Devices
**Category:** Accelerometer
**Transports:** SPI
**Datasheet:** `datasheets/accelerometer/adxl362.pdf`
**Spec:** `specs/accelerometer/adxl362.md`

## Overview

The ADXL362 is an ultralow power, 3-axis MEMS accelerometer that samples the full bandwidth at all data rates (no power duty-cycling, so no aliasing). It draws under 2 µA at 100 Hz and just 270 nA in motion-triggered wake-up mode — well suited to coin-cell and energy-harvested designs. Selectable ±2/±4/±8 *g* ranges, a 512-sample FIFO, an on-chip temperature sensor, and autonomous activity/inactivity detection with two independently mappable interrupt pins round out the feature set. Unlike the ADXL345, the ADXL362 is **SPI-only** — there is no I²C mode.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Measurement ranges | ±2, ±4, ±8 g |
| Resolution | 12-bit (also 8-bit MSB-only registers for lower bus/power cost) |
| Output data rate | 12.5 Hz – 400 Hz |
| FIFO | 512 samples; disabled, oldest-saved, stream, triggered modes |
| Supply voltage | 1.6–3.5 V |
| Current draw | ~1.8 µA @ 100 Hz normal mode; 270 nA in wake-up mode |
| SPI max clock | 8 MHz |
| SPI mode | Mode 0 (CPOL=0, CPHA=0), MSB first, CS active low, 4-wire only |
| DEVID_AD / DEVID_MST / PARTID | `0xAD` / `0x1D` / `0xF2` |

## Sensible defaults

±2 *g* range, 100 Hz ODR, ODR/4 antialiasing bandwidth, normal noise mode, continuous measurement mode (not wake-up), FIFO disabled, no interrupts mapped.

## Minimal vs Full

- **Minimal** — the defaults above. `read()` only (x, y, z in *g*).
- **Full** — adds range/ODR/bandwidth/noise-mode selection, wake-up mode with autosleep, external clock and external sample-sync trigger, 8-bit low-resolution reads, temperature, referenced/absolute activity and inactivity detection with default/linked/loop linking, 512-sample FIFO configuration and draining, independent INT1/INT2 source mapping and polarity, and self-test.

## Quick start

**Python (MicroPython)**
```python
from machine import SPI, Pin
from periph.connection.spi_micropython import SPIConnection
from periph.chips.accelerometer.adxl362 import ADXL362Minimal

spi = SPI(1, baudrate=8_000_000, polarity=0, phase=0)
cs = Pin(5, Pin.OUT)
connection = SPIConnection(spi, cs)
accel = ADXL362Minimal(connection)
x, y, z = accel.read()
print(f"x={x:.3f} y={y:.3f} z={z:.3f} g")
```

**C++ (Arduino)**
```cpp
#include <SPI.h>
#include "SPIConnectionArduino.h"
#include "ADXL362.h"

SPIConnectionArduino connection(SPI, /*cs=*/5);
ADXL362Minimal<SPIConnectionArduino> accel(connection);

void loop() {
    float x, y, z;
    accel.read(x, y, z);
    Serial.printf("x=%.3f y=%.3f z=%.3f g\n", x, y, z);
    delay(100);
}
```

**Rust (Linux)**
```rust
use linux_embedded_hal::{SpidevBus, SysfsPin};
use periph::chips::accelerometer::Adxl362Minimal;

let mut accel = Adxl362Minimal::new(spi_device, cs_pin).unwrap();
let (x, y, z) = accel.read().unwrap();
println!("x={:.3} y={:.3} z={:.3} g", x, y, z);
```

**Go**
```go
connection, _ := connection.NewSPIConnection(0, 0, 0, 8_000_000, nil, nil)
accel, _ := accelerometer.NewADXL362Minimal(connection)
x, y, z, _ := accel.Read()
fmt.Printf("x=%.3f y=%.3f z=%.3f g\n", x, y, z)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.SPIConnection;
import it.uhde.periph.chips.accelerometer.Adxl362Minimal;

try (var connection = new SPIConnection(0, 0, 0, 8_000_000)) {
    var accel = new Adxl362Minimal(connection);
    float[] xyz = accel.read();
    System.out.printf("x=%.3f y=%.3f z=%.3f g%n", xyz[0], xyz[1], xyz[2]);
}
```

**Node.js**
```js
const { SPIConnection } = require('periph/src/connection/spi');
const { ADXL362Minimal } = require('periph/src/chips/accelerometer/adxl362');

(async () => {
    const connection = new SPIConnection(0, 0, { mode: 0, maxSpeedHz: 8_000_000 });
    const accel = new ADXL362Minimal(connection);
    const { x, y, z } = await accel.read();
    console.log(`x=${x.toFixed(3)} y=${y.toFixed(3)} z=${z.toFixed(3)} g`);
    await connection.close();
})();
```

## Ultralow-power wake-up mode

The chip's standout feature is autonomous, host-free motion detection: configure activity/inactivity thresholds in loop-linked mode, map the AWAKE status to an INT pin, and enable wake-up mode — the accelerometer then draws ~270 nA while stationary and can drive a power switch or wake a host processor the instant motion is detected, with zero polling required in between. See the spec's Demo section and the datasheet's "Autonomous Motion Switch" application example for the full register sequence.

## Sigrok decoder

Decoder `adxl362` (`sigrok/adxl362/`) stacks on the `spi` decoder, decoding the 3-command protocol (register read/write/FIFO read). See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
