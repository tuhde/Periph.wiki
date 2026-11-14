# HTU21D-F — Humidity and Temperature Sensor

**Manufacturer:** Measurement Specialties (TE Connectivity)  
**Category:** `humidity`  
**Transports:** I²C  
**Datasheet:** `datasheets/humidity/htu21df.pdf`  
**Spec:** `specs/humidity/htu21df.md`

Digital relative-humidity and temperature sensor (±2 %RH, ±0.3 °C) with selectable resolution, on-chip heater, end-of-battery flag and CRC-8; PTFE-filtered variant of the HTU21D.

## Key parameters

| Parameter | Value |
|-----------|-------|
| I²C address | `0x40` (fixed) |
| Supply | 1.5–3.6 V |
| Resolution | RH 12 bit / T 14 bit (default); 8/12, 10/13, 11/11 selectable |
| Conversion (max) | 16 ms RH (12 bit), 50 ms T (14 bit) |
| Commands | `0xE3/0xE5` hold, `0xF3/0xF5` no hold, `0xE6/0xE7` user reg, `0xFE` reset |
| CRC | CRC-8, polynomial `0x131` |

## Quick start

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.humidity.htu21df import HTU21DFMinimal
import time

connection = I2CConnection(0x40)                                         # Create I²C connection, (addr=0x40) → Connection
sensor = HTU21DFMinimal(connection)                                      # Create HTU21D-F driver, (connection) → None
sensor.init()                                                            # Soft reset, () → None

while True:
    t, rh = sensor.read()                                                # Read temperature and humidity, () → (float °C, float %RH)
    print('%.2f C, %.1f %%RH' % (t, rh))
    time.sleep(2)
```

**C++ (Linux; same driver code on Arduino, Zephyr, ESP-IDF, Pico SDK, STM32Cube)**
```cpp
#include "I2CConnectionLinux.h"
#include "HTU21DF.h"

int main() {
    I2CConnectionLinux connection(1, 0x40);

    HTU21DFMinimal sensor(connection);                                  // Create HTU21D-F driver, (connection) → void
    sensor.init();                                                      // Soft reset, () → void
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
const { HTU21DFMinimal } = require('periph/src/chips/humidity/htu21df');

const I2C_BUS  = parseInt(process.env.I2C_BUS  || '1', 10);
const I2C_ADDR = parseInt(process.env.I2C_ADDR || '0x40', 16);
const sleep = (ms) => new Promise(r => setTimeout(r, ms));

const connection = new I2CConnection(I2C_BUS, I2C_ADDR);                  // Create I²C connection, (bus=1, addr=0x40) → Connection
const sensor = new HTU21DFMinimal(connection);                            // Create HTU21D-F driver, (connection) → void

async function main() {
    await sensor.init();                                                 // Soft reset, () → void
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
use periph::chips::humidity::HTU21DFMinimal;

let dev = I2cdev::new(format!("/dev/i2c-{}", 1)).expect("open i2c bus");
#[allow(unused_mut)]
let mut delay = Delay;
#[allow(unused_macros)]
macro_rules! sleep_ms { ($n:expr) => { std::thread::sleep(std::time::Duration::from_millis($n)) }; }

// Create HTU21D-F driver, (i2c, 0x40=0x40) → HTU21DF
let mut chip = HTU21DFMinimal::new(dev, 0x40);
// Soft reset, (delay) → Result<()>
chip.init(&mut delay).expect("init");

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

conn, err := connection.NewI2CConnection(1, uint8(0x40), nil, nil) // Create I2C connection, (bus=1, addr=0x40) → (*I2CConnection, error)
chk(err)
defer conn.Close()

chip := humidity.NewHTU21DFMinimal(conn) // Create HTU21D-F driver, (connection) → *HTU21DFMinimal
chk(chip.Init())                         // Soft reset, () → error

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
import it.uhde.periph.chips.humidity.HTU21DFMinimal;

try (var connection = new I2CConnection(1, addr)) {
    var sensor = new HTU21DFMinimal(connection);                                             // Create HTU21D-F driver, (connection) → void
    sensor.init();                                                                          // Soft reset, () → void

    while (true) {
        double[] v = sensor.read();                                                 // Read temperature and humidity, () → double[] {°C, %RH}
        System.out.printf("%.2f C, %.1f %%RH%n", v[0], v[1]);
        Thread.sleep(2000);
    }
}
```

**Node-RED** — node `htu21df` in `node-red-contrib-periph-humidity`: place the node on a flow, set the bus and address (or pin) in its config, and inject a message to trigger it. Import `examples/htu21df/demo.json` for a working flow.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
