# HUB75 Panel — RGB LED Matrix

**Manufacturer:** various  
**Category:** `led`  
**Transports:** HUB75 / HUB75E  
**Datasheet:** none (no common datasheet for these modules)  
**Spec:** `specs/led/hub75_panel.md`, `specs/transport_hub75.md`

> **Status: specified, not implemented.** The code below shows the planned API and does not run yet.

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

## Quick start (planned API)

**Python (MicroPython on RP2)**
```python
from periph.connection.hub75_micropython import HUB75Connection
from periph.chips.led.hub75_panel import HUB75PanelMinimal

connection = HUB75Connection(pins, clock_hz=10_000_000)  # pins: see the transport spec
panel = HUB75PanelMinimal(connection)                    # one 64x32 panel
panel.fill(255, 0, 0)                                    # all red
panel.off()
```

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
|  |  | — | — |  |  | — |  |

Empty means not implemented yet, — means not planned.

- **Panel driver planned:** MicroPython (RP2 only), CircuitPython, C++ (Pico SDK; ESP-IDF and Arduino on ESP32 / ESP32-S3), Rust (ESP32-S3).
- **Already implemented:** the HUB75 connection on those targets and the sigrok decoder `hub75` (see [[Sigrok]]). Only the C++ Pico SDK connection has been tested on hardware (Pico 2, 64×64 panel, 1/32 scan).
- **Deferred:** Go (TinyGo), C++ Zephyr, STM32Cube and Linux.
- **Not planned:** Node.js, Node-RED, JVM, and other Linux userspace targets, which cannot produce the required timing.
- **No UIFlow blocks:** M5Stack devices use ESP32, which the MicroPython connection does not support.
