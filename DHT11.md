# DHT11 — Temperature/humidity sensor (single-wire)

**Manufacturer:** ASAIR (Aosong Electronics)  
**Category:** `humidity`  
**Transports:** DHTxx single-wire (see [[Connections]])  
**Datasheet:** `datasheets/humidity/dht11.pdf`  
**Spec:** `specs/humidity/dht11.md`

Low-cost combined temperature and humidity sensor with a factory-calibrated digital output. An internal 8-bit microcontroller handles signal conditioning and protocol, delivering a 40-bit reading over a single bidirectional data line. Each read returns the sensor's most recently completed measurement, not a fresh instantaneous conversion. Maximum sampling rate is one reading every 2 seconds.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Temperature range | 0 to +50 °C |
| Temperature accuracy | ±2 °C |
| Humidity range | 20–90 %RH |
| Humidity accuracy | ±5 %RH |
| Resolution | 8-bit (1 °C, 1 %RH) |
| Minimum sampling interval | 2 s |
| Power-up stabilisation | ≥ 1 s |
| Supply voltage | 3–5.5 V |
| Interface | Single-wire (DHTxx protocol), no fixed address |
| Pull-up | 4.7 kΩ to VCC on DATA line required |
| Package | 4-pin (VCC, DATA, NC, GND) |

## Data frame (40 bits)

| Bits | Field | Notes |
|------|-------|-------|
| [39:32] | Humidity integer | %RH integer part |
| [31:24] | Humidity decimal | Always `0x00` for DHT11 |
| [23:16] | Temperature integer | °C integer part |
| [15:8] | Temperature decimal | Fractional °C; bit 7 = sign (1 = negative) |
| [7:0] | Checksum | `= (byte0 + byte1 + byte2 + byte3) & 0xFF` |

## Quick start

**Python (MicroPython/CircuitPython/Linux)**
```python
from periph.connection.dhtxx_auto import DHTxxConnection
from periph.chips.humidity.dht11 import DHT11Minimal

connection = DHTxxConnection(4)   # GPIO pin 4
dht = DHT11Minimal(connection)
t, h = dht.read()
print(t, "°C", h, "%RH")
```

**C++ (Arduino)**
```cpp
#include "DHTxxConnection.h"
#include "DHT11.h"

DHTxxConnection connection(4);   // GPIO pin 4
DHT11Minimal dht(connection);
float t, h;
dht.read(t, h);
Serial.print(t); Serial.print(" C, "); Serial.print(h); Serial.println(" %RH");
```

**Rust**
```rust
use linux_embedded_hal::CdevPin;
use periph::chips::humidity::Dht11Minimal;
use periph::connection::dhtxx::DHTxxConnectionLinux;

let connection = DHTxxConnectionLinux::new(pin);
let mut dht = Dht11Minimal::new(connection);
let (t, h) = dht.read().unwrap();
println!("{} C, {} %RH", t, h);
```

**Go**
```go
connection, _ := connection.NewDHTxxConnection(4, -1, nil)
dht, _ := humidity.NewDHT11Minimal(connection)
t, h, _ := dht.Read()
fmt.Printf("T=%.1f C  H=%.1f %%RH\n", t, h)
```

**JVM (Java)**
```java
import it.uhde.periph.connection.DHTxxConnection;
import it.uhde.periph.chips.humidity.Dht11Minimal;

try (var connection = new DHTxxConnection("/dev/gpiochip0", 4)) {
    var dht = new Dht11Minimal(connection);
    double[] r = dht.read();   // [t°C, h%RH]
    System.out.println(r[0] + " C, " + r[1] + " %RH");
}
```

**Node.js**
```js
const { DHTxxConnection } = require('periph/src/connection/dhtxx');
const { DHT11Minimal } = require('periph/src/chips/humidity/dht11');

const connection = new DHTxxConnection(4);   // GPIO pin 4
const dht = new DHT11Minimal(connection);
const r = dht.read();
console.log(r.temperature, '°C', r.humidity, '%RH');
connection.close();
```

## Sigrok decoder

Sigrok decoding is provided by the shared `dhtxx` decoder (`sigrok/dhtxx/`), which stacks under the DHTxx single-wire connection and decodes the protocol framing, bits, and bytes common to the whole DHTxx family. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Frames | `start` | Host start signal (line pulled low to begin a transaction) |
| Frames | `response` | Sensor response (presence acknowledgement) |
| Bits | `bit` | Each decoded data bit |
| Bytes | `byte` | Decoded byte (humidity/temperature/checksum) |
| Bytes | `checksum` | Checksum verification result (OK / mismatch) |
| Warnings | `warning` | Malformed timing or unexpected bit/byte count |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
