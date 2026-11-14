# SHT31 — Humidity and Temperature Sensor

**Manufacturer:** Sensirion  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/sht31.pdf`  
**Spec:** `specs/humidity/sht31.md`

SHT3x-DIS digital humidity and temperature sensor with 16-bit results, single-shot and periodic acquisition, CRC-8, heater and a status register.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x44` (ADDR low) / `0x45` (ADDR high) |
| Supply | 2.4–5.5 V |
| Max I²C clock | 1 MHz |
| Accuracy | ±2 %RH, ±0.2 °C (typ.) |
| Measurement time | 4 / 6 / 15 ms max (low / medium / high repeatability) |
| Periodic rates | 0.5, 1, 2, 4, 10 mps (+ ART 4 Hz) |
| CRC | CRC-8, polynomial `0x31`, init `0xFF` |

## Quick start

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.humidity.sht31 import SHT31Minimal
import time

connection = I2CConnection(0x44)                                         # Create I²C connection, (addr=0x44) → Connection
sensor = SHT31Minimal(connection)                                        # Create SHT31 driver, (connection) → None

while True:
    t, rh = sensor.read()                                                # Read temperature and humidity, () → (float °C, float %RH)
    print('%.2f C, %.1f %%RH' % (t, rh))
    time.sleep(2)
```

**C++ (Linux; same driver code on Arduino, Zephyr, ESP-IDF, Pico SDK, STM32Cube)**
```cpp
#include "I2CConnectionLinux.h"
#include "SHT31.h"

int main() {
    I2CConnectionLinux connection(1, 0x44);

    SHT31Minimal sensor(connection);                                    // Create SHT31 driver, (connection) → void
    float t = 0, rh = 0;

    while (true) {
        bool ok = sensor.read(t, rh);                                   // Read temperature and humidity, (t, rh) → bool °C, %RH
        printf("%.2f C, %.1f %%RH (ok=%u)\n", t, rh, (unsigned)ok);
        usleep(2000 * 1000);
    }
}
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { SHT31Minimal } = require('periph/src/chips/humidity/sht31');

const I2C_BUS  = parseInt(process.env.I2C_BUS  || '1', 10);
const I2C_ADDR = parseInt(process.env.I2C_ADDR || '0x44', 16);
const sleep = (ms) => new Promise(r => setTimeout(r, ms));

const connection = new I2CConnection(I2C_BUS, I2C_ADDR);                  // Create I²C connection, (bus=1, addr=0x44) → Connection
const sensor = new SHT31Minimal(connection);                             // Create SHT31 driver, (connection) → void

async function main() {
    while (true) {
        const [t, rh] = await sensor.read();                             // Read temperature and humidity, () → [number °C, number %RH]
        console.log('%s C, %s %%RH', t.toFixed(2), rh.toFixed(1));
        await sleep(2000);
    }
}

main().catch(err => { console.error(err); process.exit(1); });
```

**Rust**
```rust
use linux_embedded_hal::{Delay, I2cdev};
use periph::chips::humidity::Sht31Minimal;

let dev = I2cdev::new(format!("/dev/i2c-{}", 1)).expect("open i2c bus");
#[allow(unused_mut)]
let mut delay = Delay;
#[allow(unused_macros)]
macro_rules! sleep_ms { ($n:expr) => { std::thread::sleep(std::time::Duration::from_millis($n)) }; }

// Create SHT31 driver, (i2c, 0x44=0x44, delay) → Result
let mut chip = Sht31Minimal::new(dev, 0x44, &mut delay).expect("init");

loop {
    // Read temperature and humidity, (delay) → Result<(f32 °C, f32 %RH)>
    let (t, rh) = chip.read(&mut delay).expect("read");
    println!("{:.2} C, {:.1} %RH", t, rh);
    sleep_ms!(2000);
}
```

**Go**
```go
import (
	"github.com/tuhde/Periph/go/periph/chips/humidity"
	"github.com/tuhde/Periph/go/periph/connection"
)

conn, err := connection.NewI2CConnection(1, uint8(0x44), nil, nil) // Create I2C connection, (bus=1, addr=0x44) → (*I2CConnection, error)
chk(err)
defer conn.Close()

chip, err := humidity.NewSHT31Minimal(conn) // Create SHT31 driver, (connection) → (*SHT31Minimal, error)
chk(err)

for {
	t, rh, err := chip.Read() // Read temperature and humidity, () → (float32 °C, float32 %RH, error)
	chk(err)
	fmt.Printf("%.2f C, %.1f %%RH\n", t, rh)
	time.Sleep(2 * time.Second)
}
```

**Java (Kotlin and Groovy are analogous)**
```java
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.humidity.SHT31Minimal;

try (var connection = new I2CConnection(1, addr)) {
    var sensor = new SHT31Minimal(connection);                                      // Create SHT31 driver, (connection) → void

    while (true) {
        double[] v = sensor.read();                                                 // Read temperature and humidity, () → double[] {°C, %RH}
        System.out.printf("%.2f C, %.1f %%RH%n", v[0], v[1]);
        Thread.sleep(2000);
    }
}
```

**Node-RED** — node `sht31` in `node-red-contrib-periph-humidity`: place the node on a flow, set the bus and address (or pin) in its config, and inject a message to trigger it. Import `examples/sht31/demo.json` for a working flow.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
