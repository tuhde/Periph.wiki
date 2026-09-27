# SK6812RGBW — Addressable RGBW LED

**Manufacturer:** Normand Electronic  
**Category:** `led`  
**Transports:** NeoPixel (single-wire NZR via SPI bit-encoding)  
**Datasheet:** `datasheets/led/SK6812RGBW.pdf`  
**Spec:** `specs/led/sk6812rgbw.md`

Addressable RGBW LED with integrated control IC in a 5050 SMD package. Extends the WS2812B protocol to four channels: red, green, blue, and a dedicated white LED element. 32-bit colour per pixel (8-bit per channel, GRBW wire order). Pixels cascade via DIN → DOUT; the host drives the entire chain from a single GPIO or SPI-MOSI line. A ≥80 µs reset pulse latches all pixel values simultaneously.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Channels | 4 (R, G, B, W) |
| Bits per pixel | 32 (8 per channel) |
| Wire channel order | GRBW (Green, Red, Blue, White) |
| Data rate | 800 kHz NZR (encoded via 2.4 MHz SPI) |
| Reset pulse | ≥80 µs low |
| Supply voltage | 4.5–5.5 V (LED) |
| Max pixels at 30 fps | ~768 |

## Quick start

**Python (MicroPython)**
```python
from machine import Pin
from periph.connection.neopixel_micropython import NeoPixelConnection
from periph.chips.led.sk6812rgbw import SK6812RGBWMinimal

connection = NeoPixelConnection(Pin(6), freq=2_400_000)
strip = SK6812RGBWMinimal(connection, 8)   # 8 pixels
strip.fill(255, 0, 0, 0)                  # all red
strip.fill(0, 0, 0, 255)                  # warm white via W channel
strip.off()
```

**C++ (Arduino)**
```cpp
#include "NeoPixelConnection.h"
#include "SK6812RGBW.h"

NeoPixelConnection connection(6);            // GPIO pin 6
SK6812RGBWMinimal strip(connection, 8);
strip.begin();
strip.fill(0, 0, 0, 255);                  // warm white via W channel
```

**Rust**
```rust
use linux_embedded_hal::spidev::Spidev;
use periph::chips::led::SK6812RGBWMinimal;

let spi = Spidev::open("/dev/spidev0.0").unwrap();
let mut strip = SK6812RGBWMinimal::new(spi, 8);
strip.fill(0, 0, 0, 255).unwrap();         // warm white via W channel
```

**Go**
```go
connection, _ := connection.NewNeoPixelConnection(0, 0, nil)
strip, _ := led.NewSK6812RGBWMinimal(connection, 8)
strip.Fill(0, 0, 0, 255)               // warm white via W channel
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.NeoPixelConnection;
import it.uhde.periph.chips.led.SK6812RGBWMinimal;

var connection = new NeoPixelConnection(0, 0);
var strip = new SK6812RGBWMinimal(connection, 8);
strip.fill(0, 0, 0, 255);              // warm white via W channel
connection.close();
```

**Node.js**
```js
const { NeoPixelConnection } = require('periph/src/connection/neopixel');
const { SK6812RGBWMinimal } = require('periph/src/chips/led/sk6812rgbw');

const connection = new NeoPixelConnection(0, 0);
const strip = new SK6812RGBWMinimal(connection, 8);

(async () => {
    await strip.fill(0, 0, 0, 255);    // warm white via W channel
    await strip.off();
    await connection.close();
})();
```

## Sigrok decoder

Decoder `sk6812rgbw` (`sigrok/sk6812rgbw/`) stacks on the `neopixel` decoder (which decodes single-wire NZR bit timing from a raw `logic` channel into a byte stream) — no I²C/SPI address involved. It groups the byte stream into 32-bit GRBW pixels. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli, including the three-level stack (`logic` → `neopixel` → `sk6812rgbw`).

| Row | Annotation | Meaning |
|-----|------------|---------|
| Pixels | `pixel` | One decoded pixel, with its position in the chain and decoded G/R/B/W values |
| Warnings | `warning` | Byte count not a multiple of 4, or a reset gap in the wrong place |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
