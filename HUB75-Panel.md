# HUB75 Panel — RGB LED Matrix

**Manufacturer:** various  
**Category:** `led`  
**Transports:** HUB75 / HUB75E  
**Datasheet:** none (no common datasheet for these modules)  
**Spec:** `specs/led/hub75_panel.md`, `specs/transport_hub75.md`

> **Status: implemented, tested on hardware with a single upright panel (C++, Pico SDK).** The mapping of chained and rotated panels is checked by unit tests only; run the demo's orientation pattern on your arrangement.

Generic driver for RGB LED matrix panels with a HUB75 connector, single or chained. A panel has no frame buffer: the controller refreshes it continuously and creates the shades by binary code modulation. The connection holds the wiring and the refresh engine; the panel driver holds the panel geometry, the arrangement of chained panels and the drawing operations.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Panel sizes | height 16, 32 or 64 pixels; width configurable (default 64×32) |
| Scan | 1/2 to 1/32 (default `height / 2`) |
| Shift clock | up to 25 MHz (default 10 MHz) |
| Colour depth | 1–10 bit planes per channel (default 8) |
| Refresh rate | at least 100 Hz by default |
| Dithering | none (default) or ordered |
| Correction | gamma and gain per colour, optionally per panel |
| Chaining | grids of panels, progressive or serpentine, picture rotation |

## Wiring

2×8 pin connector, input side:

| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | R1 | 2 | G1 |
| 3 | B1 | 4 | GND |
| 5 | R2 | 6 | G2 |
| 7 | B2 | 8 | E (GND on panels without E) |
| 9 | A | 10 | B |
| 11 | C | 12 | D |
| 13 | CLK | 14 | LAT |
| 15 | OE | 16 | GND |

Some 1/32 scan panels carry E on pin 4. Panel inputs are 5 V logic: use a 74HCT245 or 74AHCT245 buffer. Power the panel from its own 5 V supply and connect all grounds.

## Quick start

**Python (MicroPython on RP2)**
```python
from periph.connection.hub75_base import HUB75Pins
from periph.connection.hub75_micropython import HUB75Connection
from periph.chips.led.hub75_panel import HUB75PanelMinimal

pins = HUB75Pins(r1=0, g1=1, b1=2, r2=3, g2=4, b2=5, a=6, b=7, c=8, d=9,
                 clk=11, lat=12, oe=13)
panel = HUB75PanelMinimal(HUB75Connection(pins))   # one 64x32 panel
panel.fill(255, 0, 0)                              # all red
panel.off()
```

**C++ (Pico SDK)**
```cpp
HUB75Pins pins;  // set r1..b2, a..d, clk, lat, oe
static HUB75ConnectionPicoSDK connection(pins);
static HUB75PanelMinimal panel(connection);        // one 64x32 panel
panel.fill(255, 0, 0);
```

**Rust (ESP32-S3)**
```rust
// connection: a Hub75Connection with an Esp32S3Engine; buffer: [u8; 64 * 32 * 3]
let mut panel = Hub75PanelMinimal::new(connection, &mut buffer, 64, 32)?;
panel.fill(255, 0, 0)?;
```

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | — | — | ✓ |  | — | — |

Empty means not implemented yet, — means not planned.

- **Implemented:** MicroPython (RP2 only), CircuitPython, C++ (Pico SDK; ESP-IDF and Arduino on ESP32 / ESP32-S3), Rust (ESP32-S3).
- **Hardware testing:** C++ Pico SDK only (Pico 2, one 64×64 panel, 1/32 scan): connection and panel driver, including the mounting rule for a single upright panel. Chained panels, rotation and the other languages and platforms are untested on hardware.
- **Sigrok:** there is no chip-level decoder; the transport decoder `hub75` (see [[Sigrok]]) covers the signals.
- **Deferred:** Go (TinyGo), C++ Zephyr, STM32Cube and Linux.
- **Not planned:** Node.js, Node-RED, JVM, and other Linux userspace targets, which cannot produce the required timing.
- **No UIFlow blocks:** M5Stack devices use ESP32, which the MicroPython connection does not support.
