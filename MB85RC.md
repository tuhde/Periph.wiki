# MB85RC

**Manufacturer:** Fujitsu Semiconductor (RAMXEED)
**Category:** Memory (FRAM)
**Transports:** I²C
**Datasheet:** `datasheets/memory/mb85rc.pdf` (MB85RC256V)
**Spec:** `specs/memory/mb85rc.md`

## Overview

I²C ferroelectric RAM: non-volatile like EEPROM, but writes happen at bus speed with no write cycle, no pages and no ACK polling, and endurance is ≥ 10¹² cycles per byte. The spec covers the **MB85RC256V** (32 KiB); other family members differ in density and address width and are not covered.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Capacity | 256 Kbit (32,768 × 8) |
| Addressing | 15-bit, two address bytes (high first) |
| Clock | up to 1 MHz (Fm+) |
| Endurance / retention | ≥ 10¹² cycles / 10 years at +85 °C |
| Supply voltage | 2.7–5.5 V |
| Current | ≤ 200 µA at 1 MHz; 27 µA standby (typ.) |
| Write protect | WP pin (H = protected), internally pulled low |

## Address table

| Address | A2 A1 A0 |
|---------|----------|
| `0x50`–`0x57` | `000`–`111` |

The 3-byte Device ID (`0x00A510`) is read via the reserved address `0x7C`, which Linux `i2c-dev` may refuse.

## Minimal vs Full

- **Minimal** — `read_byte`, `write_byte`.
- **Full** — adds chunked sequential `read` / `write`, `fill`, `size` and `read_device_id`.

## Quick start

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.memory.mb85rc import MB85RCMinimal
import time

connection = I2CConnection(0x50, reg_bytes=2)                                         # Create I2C connection, (addr=0x50, reg_bytes=2) → Connection
fram = MB85RCMinimal(connection)                                                      # Create MB85RC driver, (connection) → None

counter = 0
while True:
    fram.write_byte(0x0000, counter)                                                  # Write a single byte, (address 0–32767, value 0–255) → None
    value = fram.read_byte(0x0000)                                                    # Read a single byte, (address 0–32767) → int
    print('Stored:', value)
    counter = (counter + 1) & 0xFF
    time.sleep(1)
```

**C++ (Linux; same driver code on Arduino, Zephyr, ESP-IDF, Pico SDK, STM32Cube)**
```cpp
#include "I2CConnectionLinux.h"
#include "MB85RC.h"

int main() {
    I2CConnectionLinux connection(1, 0x50, nullptr, nullptr, 2);          // Create I2C connection, (bus, addr, int=null, en=null, reg_bytes=2)
    MB85RCMinimal fram(connection);                                             // Create MB85RC driver, (connection) → void
    uint8_t counter = 0;
    while (true) {
        fram.write_byte(0x0000, counter);                                   // Write a single byte, (address 0–32767, value 0–255) → bool
        uint8_t value = fram.read_byte(0x0000);                             // Read a single byte, (address 0–32767) → uint8_t
        printf("Stored: %u\n", (unsigned)value);
        counter++;
        sleep_ms(1000);
    }
}
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { MB85RCMinimal } = require('periph/src/chips/memory/mb85rc');

const connection = new I2CConnection(1, 0x50, null, null, 2);                    // Create I2C connection, (bus=1, addr=0x50, intPin=null, enPin=null, regBytes=2) → Connection
const fram = new MB85RCMinimal(connection);                                      // Create MB85RC driver, (connection) → void

let counter = 0;
setInterval(async () => {
    await fram.writeByte(0x0000, counter);                                       // Write a single byte, (address 0–32767, value 0–255) → void
    const value = await fram.readByte(0x0000);                                   // Read a single byte, (address 0–32767) → number
    console.log('Stored:', value);
    counter = (counter + 1) & 0xFF;
}, 1000);
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::memory::Mb85rcMinimal;
use std::thread::sleep;
use std::time::Duration;

let dev = I2cdev::new(format!("/dev/i2c-{}", 1)).expect("open i2c bus");
let mut chip = Mb85rcMinimal::new(dev, 0x50);                                                            // Create MB85RC driver, (i2c, addr=0x50) → Self

let mut counter: u8 = 0;
loop {
    chip.write_byte(0x0000, counter).expect("write_byte");                                    // Write a single byte, (address 0–32767, value 0–255) → Result<()>
    let value = chip.read_byte(0x0000).expect("read_byte");                                   // Read a single byte, (address 0–32767) → Result<u8>
    println!("Stored: {}", value);
    counter = counter.wrapping_add(1);
    sleep(Duration::from_secs(1));
}
```

**Go**
```go
import (
	"github.com/tuhde/Periph/go/periph/chips/memory"
	"github.com/tuhde/Periph/go/periph/connection"
)

conn, err := connection.NewI2CConnectionWithWidth(1, uint8(0x50), 2, nil, nil) // Create I2C connection, (bus=1, addr=0x50, regBytes=2) → (*I2CConnection, error)
if err != nil {
	panic(err)
}
defer conn.Close()

chip, err := memory.NewMB85RCMinimal(conn) // Create MB85RC driver, (connection) → (*MB85RCMinimal, error)
if err != nil {
	panic(err)
}

for counter := byte(0); ; counter++ {
	if err := chip.WriteUserByte(0x0000, counter); err != nil { // Write a single byte, (address 0–32767, value 0–255) → error
		panic(err)
	}
	v, err := chip.ReadUserByte(0x0000) // Read a single byte, (address 0–32767) → (byte, error)
	if err != nil {
		panic(err)
	}
	fmt.Printf("Stored: %d\n", v)
	time.Sleep(time.Second)
}
```

**Java (Kotlin and Groovy are analogous)**
```java
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.memory.MB85RCMinimal;

try (var connection = new I2CConnection(1, 0x50, null, null, 2)) {   // open I²C bus 1, device 0x50, (bus, address, intPin, enPin, regBytes=2) → I2CConnection
    var fram = new MB85RCMinimal(connection);                        // construct driver, (connection) → MB85RCMinimal

    for (int i = 0; i < 5; i++) {
        fram.writeByte(0x0000, i);                                   // write a single byte, (address 0–32767, value 0–255) → void
        int value = fram.readByte(0x0000);                           // read a single byte, (address 0–32767) → int
        System.out.println("Stored: " + value);
        Thread.sleep(1000);
    }
}
```

**Node-RED** — node `mb85rc` in `node-red-contrib-periph-memory`: place the node on a flow, set the bus and address (or pin) in its config, and inject a message to trigger it. Import `examples/mb85rc/demo.json` for a working flow.

## Notes

- No page boundaries and no write delay; sequential access wraps from `0x7FFF` to `0x0000` in hardware, so the driver rejects ranges that would wrap.
- Transfers are chunked (default 30 bytes) for bus layers with small buffers (Arduino `Wire`).
- Write-protect behaviour on the bus is undocumented; verify with a read-back.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
