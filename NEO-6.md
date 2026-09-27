# NEO-6 — u-blox GPS Receiver Module

**Manufacturer:** u-blox  
**Category:** `gnss`  
**Transports:** UART (primary), I²C (DDC), SPI  
**Datasheet:** `datasheets/gnss/neo-6.pdf`  
**Spec:** `specs/gnss/neo-6.md`

50-channel GPS receiver module based on the u-blox 6 positioning engine. TTFF under 1 second (hot start), –162 dBm tracking sensitivity, 2.5 m horizontal position accuracy (GPS), 0.1 m/s velocity accuracy. All three transport interfaces expose the same NMEA/UBX byte stream; no configuration is required for basic position reading. 16.0 × 12.2 × 2.4 mm LCC package.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Channels | 50 |
| TTFF cold start | 26 s (typ, –130 dBm) |
| TTFF warm start | 26 s (typ) |
| TTFF hot start | 1 s (typ) |
| Tracking sensitivity | –162 dBm |
| Position accuracy (GPS) | 2.5 m CEP |
| Position accuracy (SBAS) | 2.0 m CEP |
| Velocity accuracy | 0.1 m/s |
| Max navigation rate | 5 Hz (NEO-6G/Q/T) |
| Supply voltage | 1.75–1.95 V (NEO-6G); 2.7–3.6 V (others) |
| Tracking current | 40–47 mA (max performance, VCC=3.0 V) |
| Package | LCC, 16.0 × 12.2 × 2.4 mm |
| Default UART baud | 9600, 8N1 |
| Default protocol | NMEA 2.3 (GGA, RMC, GSA, GSV, GLL, VTG, TXT) |
| Default nav rate | 1 Hz |

## Transport interfaces

| Interface | Address / Mode | Max clock | Notes |
|-----------|---------------|-----------|-------|
| UART | — | 115200 baud max | Primary; default 9600 8N1; no flow control |
| I²C (DDC) | `0x42` (default) | 100 kHz | Standard mode only; read via reg 0xFF (data stream); 0xFD/0xFE = available byte count |
| SPI | Mode 0 (default) | 200 kHz (FW7) | Back-to-back full-duplex; 0xFF on MISO = no data; 500 µs CS init, 1 ms CS deselect |

## DDC (I²C) register map

| Register | Description |
|----------|-------------|
| `0x00`–`0xFC` | Reserved (undefined) |
| `0xFD` | High byte of bytes available in transmit buffer |
| `0xFE` | Low byte of bytes available in transmit buffer |
| `0xFF` | Data stream (next byte from FIFO; `0xFF` when empty) |

## Default output sentences

| Sentence | Content |
|----------|---------|
| GGA | Position, fix quality, satellites used, HDOP, altitude MSL |
| RMC | Position, status, speed (knots), course, UTC date/time |
| GSA | Active satellites, fix type, PDOP/HDOP/VDOP |
| GSV | Satellites in view, elevation, azimuth, SNR |
| GLL | Position and status |
| VTG | Course and speed over ground |
| TXT | Startup text messages |

## Quick start

**Python (MicroPython — UART)**
```python
from machine import UART
from periph.connection.uart_micropython import UARTConnection
from periph.chips.gnss.neo6 import NEO6Minimal

uart = UART(1, baudrate=9600, tx=4, rx=5)
connection = UARTConnection(uart)
gps = NEO6Minimal(connection)
while True:
    if gps.update():
        print(gps.latitude, gps.longitude, gps.altitude)
```

**Python (Linux — I²C/DDC)**
```python
# swap one line for I²C transport
from periph.connection.i2c_linux import I2CConnection
connection = I2CConnection("/dev/i2c-1", 0x42)
# driver usage identical
```

**C++ (Arduino — UART)**
```cpp
#include "UARTConnection.h"
#include "NEO6.h"

UARTConnection connection(Serial1, 9600);
NEO6Minimal gps(connection);
gps.begin();
if (gps.update()) {
    Serial.println(gps.latitude());
    Serial.println(gps.longitude());
}
```

**Rust (Linux — UART)**
```rust
use linux_embedded_hal::Serial;
use periph::chips::gnss::Neo6Minimal;

let port = Serial::open("/dev/ttyS0", 9600).unwrap();
let mut gps = Neo6Minimal::new(port).unwrap();
if gps.update().unwrap() {
    println!("{} {}", gps.latitude().unwrap(), gps.longitude().unwrap());
}
```

**Go (Linux — UART)**
```go
connection, _ := connection.NewUARTConnection("/dev/ttyS0", 9600, nil, nil)
gps := gnss.NewNEO6Minimal(connection, "uart")
gps.Update()
fmt.Println(*gps.Latitude(), *gps.Longitude())
```

**JVM (Java — UART)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.UARTConnection;
import it.uhde.periph.chips.gnss.Neo6Minimal;

var connection = new UARTConnection("/dev/ttyS0");
var gps = new Neo6Minimal(connection);
if (gps.update()) {
    System.out.println(gps.latitude() + " " + gps.longitude());
}
connection.close();
```

**Node.js (UART)**
```js
const { UARTConnection } = require('periph/src/connection/uart');
const { NEO6Minimal } = require('periph/src/chips/gnss/neo6');

const connection = new UARTConnection('/dev/ttyS0', { baudRate: 9600 });

(async () => {
    await connection.open();
    const gps = new NEO6Minimal(connection);
    if (await gps.update()) {
        console.log(gps.latitude(), gps.longitude());
    }
    await connection.close();
})();
```

## Sigrok decoder

Decoder `neo6` (`sigrok/neo6/`) stacks on the built-in `uart` decoder — set the `uart` decoder's `baudrate` option to match the module's configured rate (9600 by default). It only covers the UART transport; I²C/SPI traffic needs the generic `i2c`/`spi` decoders without chip-specific annotation. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Sentences | `sentence` | One complete NMEA sentence or UBX message, labeled with its type (e.g. `$GPGGA`, `UBX-NAV-POSLLH`) |
| Fields | `field` | Each decoded field within a sentence/message (position, time, fix status, etc.) |
| Warnings | `warning` | Checksum mismatch, malformed frame, or unrecognized sentence/message ID |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
