# TPIC6B595 — Power Logic 8-Bit Shift Register

**Manufacturer:** Texas Instruments  
**Category:** `io_expander`  
**Transports:** SiPo (serial-in, parallel-out shift register)  
**Datasheet:** `datasheets/io_expander/tpic6b595.pdf`  
**Spec:** `specs/io_expander/tpic6b595.md`

High-voltage, medium-current power 8-bit shift register: an SN74HC595-protocol-compatible SIPO core driving eight independent 50 V / 150 mA open-drain DMOS outputs instead of small-signal push-pull pins. Built-in avalanche clamp makes it suitable for driving relays, solenoids, and LED clusters directly. Devices cascade indefinitely (SER OUT → next SER IN); a single SPI-shaped transfer addresses the whole chain. Outputs are write-only and sink-only — there is no input capability and no I²C/SPI address.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Pin count | 8 per device (DRAIN0–DRAIN7), cascadable |
| Output type | Open-drain, low-side, current-sinking only |
| Output rating | 50 V / 150 mA continuous per output; ~500 mA typical current limit |
| Logic supply | 4.5–5.5 V |
| SRCK/RCK/SRCLR min pulse width | 40 ns |
| SER IN setup/hold vs. SRCK | 20 ns / 20 ns |
| Output enable | `G`, active-low — global blank without touching latched data (also usable for PWM dimming) |
| Shift-register clear | `SRCLR`, active-low — clears the shift register only, not the outputs |
| Package | SOIC-20, PDIP-20 |

## Pin functions

| Pin | Direction | Function |
|-----|-----------|----------|
| SER IN | In | Serial data in (SPI MOSI-compatible) |
| SRCK | In | Shift register clock (SPI SCK-compatible) |
| RCK | In | Register clock — latches shifted data into the output storage register |
| SRCLR | In, active-low | Asynchronous shift-register clear (optional) |
| G | In, active-low | Output enable — forces all outputs off when HIGH (optional) |
| SER OUT | Out | Cascade tap — wire to the next device's SER IN |
| DRAIN0–DRAIN7 | Out, open-drain | 150 mA / 50 V sink outputs |

## Quick start

**Python (MicroPython)**
```python
from machine import SPI, Pin
from periph.connection.sipo_micropython import SiPoConnection
from periph.chips.io_expander.tpic6b595 import Tpic6b595Minimal

spi = SPI(1, baudrate=1_000_000, polarity=0, phase=0, sck=Pin(12), mosi=Pin(11))
connection = SiPoConnection(spi, rck=Pin(13, Pin.OUT), srclr=Pin(14, Pin.OUT), g=Pin(15, Pin.OUT))
chip = Tpic6b595Minimal(connection)

relay = chip.pin(0)
relay.on()    # sink current — relay coil energized
relay.off()   # high-impedance — relay coil de-energized
```

**C++ (Arduino)**
```cpp
#include <SPI.h>
#include "SiPoConnection.h"
#include "TPIC6B595.h"

SiPoConnection connection(SPI, /*rck=*/13, /*srclr=*/14, /*g=*/15);
Tpic6b595Minimal chip(connection);

auto led = chip.pin(0);
led.high();   // sink current — LED on
led.low();    // high-impedance — LED off
```

**Rust**
```rust
use linux_embedded_hal::{SpidevBus, CdevPin};
use periph::chips::io_expander::Tpic6b595Minimal;

let spi = SpidevBus::open("/dev/spidev0.0").unwrap();
let rck = CdevPin::new(/* ... */).unwrap();
let mut chip = Tpic6b595Minimal::new(spi, rck, None, None).unwrap();

let mut relay = chip.pin(0);
relay.set_high().unwrap();
```

**Go**
```go
connection, _ := connection.NewSIPOHardwareSPI(0, 0, 1_000_000, 17, -1, -1, nil)
chip, _ := ioexpander.NewTPIC6B595Minimal(connection, 1)
relay := chip.Pin(0)
relay.Set(true)   // sink current — relay coil energized
relay.Set(false)  // high-impedance — relay coil de-energized
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.SiPoConnection;
import it.uhde.periph.chips.io_expander.Tpic6b595Minimal;

var connection = SiPoConnection.hardware(0, 0, 17, -1, -1);
var chip = new Tpic6b595Minimal(connection);
var relay = chip.pin(0);
relay.setHigh();   // sink current — relay coil energized
relay.setLow();    // high-impedance — relay coil de-energized
connection.close();
```

**Node.js**
```js
const opengpio = require('opengpio');
const { SiPoConnection } = require('periph/src/connection/sipo');
const { Tpic6b595Minimal } = require('periph/src/chips/io_expander/tpic6b595');

const rck = new opengpio.Output(17);
const connection = new SiPoConnection(rck);
const chip = new Tpic6b595Minimal(connection, 1);
const relay = chip.pin(0);

(async () => {
    await relay.on();    // sink current — relay coil energized
    await relay.off();   // high-impedance — relay coil de-energized
})();
```

### Cascading two devices

```python
chip = Tpic6b595Full(connection, num_devices=2)   # 16 outputs, SER OUT(0) -> SER IN(1)
chip.write_all([0b00000001, 0b10000000])          # device 0 (nearest) = 0x01, device 1 (farthest) = 0x80
```

## Sigrok decoder

Decoder `tpic6b595` (`sigrok/tpic6b595/`) stacks on the `sipo` decoder and annotates per-cascaded-device DRAIN0–DRAIN7 ON/OFF state from the shifted-out bit pattern. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

| Row | Annotation | Meaning |
|-----|------------|---------|
| Data | `latch` | Latch pulse (shift register contents committed to outputs) |
| Data | `drain-on` / `drain-off` | Individual DRAINn output state after a latch |
| Status | `cleared` | All outputs cleared (SRCLR asserted) |
| Warnings | `warning` | Malformed shift sequence or unexpected bit count |

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
