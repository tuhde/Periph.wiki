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

## Quick start

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.imu.lsm6dsl import LSM6DSLMinimal
import time

connection = I2CConnection(0x6A)
imu = LSM6DSLMinimal(connection)                          # Create LSM6DSL driver, (connection) → None

while True:
    ax, ay, az = imu.accel()                               # Read 3-axis acceleration, () → (float, float, float) m/s²
    gx, gy, gz = imu.gyro()                                # Read 3-axis angular rate, () → (float, float, float) rad/s
    print('accel: %.2f %.2f %.2f  gyro: %.2f %.2f %.2f' % (ax, ay, az, gx, gy, gz))
    time.sleep(0.1)
```

**C++ (Linux; same driver code on Arduino, Zephyr, ESP-IDF, Pico SDK, STM32Cube)**
```cpp
#include "I2CConnectionLinux.h"
#include "LSM6DSL.h"

int main() {
    I2CConnectionLinux connection(1, 0x6A);

    LSM6DSLMinimal imu(connection);     // Create LSM6DSL driver, (connection) → void

    while (true) {
        float ax, ay, az, gx, gy, gz;
        imu.accel(ax, ay, az);                        // Read 3-axis acceleration, (float&, float&, float&) → void m/s²
        imu.gyro(gx, gy, gz);                         // Read 3-axis angular rate, (float&, float&, float&) → void rad/s
        printf("accel: %.2f %.2f %.2f  gyro: %.2f %.2f %.2f\n", ax, ay, az, gx, gy, gz);
        usleep(100000);
    }
}
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { LSM6DSLMinimal } = require('periph/src/chips/imu/lsm6dsl');

const I2C_BUS  = parseInt(process.env.I2C_BUS  || '1', 10);
const I2C_ADDR = parseInt(process.env.I2C_ADDR || '0x6A', 16);

const connection = new I2CConnection(I2C_BUS, I2C_ADDR);
const imu = new LSM6DSLMinimal(connection);                     // Create LSM6DSL driver, (connection) → void

async function main() {
    while (true) {
        const [ax, ay, az] = await imu.accel();                  // Read 3-axis acceleration, () → [number, number, number] m/s²
        const [gx, gy, gz] = await imu.gyro();                   // Read 3-axis angular rate, () → [number, number, number] rad/s
        console.log('accel: %s %s %s  gyro: %s %s %s',
            ax.toFixed(2), ay.toFixed(2), az.toFixed(2), gx.toFixed(2), gy.toFixed(2), gz.toFixed(2));
        await new Promise(r => setTimeout(r, 100));
    }
}

main().catch(err => { console.error(err); process.exit(1); });
```

**Rust**
```rust
use linux_embedded_hal::{Delay, I2cdev};
use periph::chips::imu::lsm6dsl::{Lsm6dslMinimal};

let dev = I2cdev::new(format!("/dev/i2c-{}", 1)).expect("open i2c bus");
let mut delay = Delay;
// Create LSM6DSL driver, (i2c, 0x6A=0x6A, delay) → Result
let mut imu = Lsm6dslMinimal::new(dev, 0x6A, &mut delay).expect("init");

loop {
    // Read 3-axis acceleration, () → Result<(f32, f32, f32)> m/s²
    let (ax, ay, az) = imu.accel().expect("read accel");
    // Read 3-axis angular rate, () → Result<(f32, f32, f32)> rad/s
    let (gx, gy, gz) = imu.gyro().expect("read gyro");
    println!("accel: {:.2} {:.2} {:.2}  gyro: {:.2} {:.2} {:.2}", ax, ay, az, gx, gy, gz);
    std::thread::sleep(std::time::Duration::from_millis(100));
}
```

**Go**
```go
import (
	"github.com/tuhde/Periph/go/periph/chips/imu"
	"github.com/tuhde/Periph/go/periph/connection"
)

conn, err := connection.NewI2CConnection(1, uint8(0x6A), nil, nil) // Create I2C connection, (bus=1, addr=0x6A) → (*I2CConnection, error)
must(err)
defer conn.Close()

chip, err := imu.NewLSM6DSLMinimal(conn) // Create LSM6DSL driver, (connection) → (*LSM6DSLMinimal, error)
must(err)

for {
	ax, ay, az, err := chip.Accel() // Read 3-axis acceleration, () → (float32, float32, float32 m/s², error)
	must(err)
	gx, gy, gz, err := chip.Gyro() // Read 3-axis angular rate, () → (float32, float32, float32 rad/s, error)
	must(err)
	fmt.Printf("accel=(%.2f %.2f %.2f) m/s2  gyro=(%.3f %.3f %.3f) rad/s\n", ax, ay, az, gx, gy, gz)
	time.Sleep(100 * time.Millisecond)
}
```

**Java (Kotlin and Groovy are analogous)**
```java
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.imu.LSM6DSLMinimal;

try (var connection = new I2CConnection(1, addr)) {
    var imu = new LSM6DSLMinimal(connection);                           // Create LSM6DSL driver, (connection) → void

    while (true) {
        double[] a = imu.accel(); // Read 3-axis acceleration, () → double[] m/s²
        double[] g = imu.gyro(); // Read 3-axis angular rate, () → double[] rad/s
        System.out.printf("accel: %.2f %.2f %.2f  gyro: %.2f %.2f %.2f%n", a[0], a[1], a[2], g[0], g[1], g[2]);
        Thread.sleep(100);
    }
}
```

**Node-RED** — node `lsm6dsl` in `node-red-contrib-periph-imu`: place the node on a flow, set the bus and address (or pin) in its config, and inject a message to trigger it. Import `examples/lsm6dsl/demo.json` for a working flow.

## Notes

- `FS_XL` register coding is ±2 / ±16 / ±4 / ±8 g; the driver exposes a monotonic index.
- Embedded-function registers (pedometer, significant motion) are written in bank A with both sensors powered down; the driver restores the ODRs afterwards.
- Sensor start-up and self-test sequence timings are not given in this datasheet revision and are driver-defined; the spec flags them for hardware verification.
- FIFO size is stated inconsistently (4 kB vs "4096 samples"); the driver uses the 11-bit count and threshold fields.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| — | — | — | — | — | — | — | — |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
