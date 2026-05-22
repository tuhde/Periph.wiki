# Transports

All transports expose the same three-method interface:

| Operation | Parameters | Returns | Notes |
|-----------|------------|---------|-------|
| `write` | `data: bytes` | — | Send bytes to the device |
| `read` | `n: int` | `bytes` | Receive n bytes |
| `write_read` | `data: bytes, n: int` | `bytes` | Write then read (repeated start / CS hold) |

Chip drivers use only these three methods — the transport is the only thing that changes between platforms.

---

## I²C

Two-wire bus (SDA + SCL). Multiple devices share the bus, addressed by 7-bit address.

**Spec:** `specs/transport_i2c.md`

### Implementations

| Platform | Class | Import path |
|----------|-------|-------------|
| MicroPython | `I2CTransport` | `periph.transport.i2c_micropython` |
| CircuitPython | `I2CTransport` | `periph.transport.i2c_circuitpython` |
| Linux kernel | `I2CTransport` | `periph.transport.i2c_linux` |
| Arduino | `I2CTransport` | `I2CTransport.h` |
| Linux GCC | `I2CTransportLinux` | `I2CTransportLinux.h` |
| Zephyr RTOS | `I2CTransportZephyr` | `I2CTransportZephyr.h` |
| Node.js | `I2CTransport` | `periph/src/transport/i2c` |
| Rust | generic over `embedded-hal::i2c::I2c` | any `embedded-hal` impl |
| JVM (Java / Kotlin / Groovy) | `I2CTransport` | `it.uhde.periph.transport.I2CTransport` |

### Construction

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.transport.i2c_micropython import I2CTransport

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
transport = I2CTransport(i2c, 0x40)
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CTransport.h"

Wire.begin(8, 9, 400000);
I2CTransport transport(Wire, 0x40);
```

**Linux (Python)**
```python
from periph.transport.i2c_linux import I2CTransport

transport = I2CTransport(bus=1, addr=0x40)  # /dev/i2c-1
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
// Pass dev directly to the chip constructor
```

**JVM (Java)**
```java
import it.uhde.periph.transport.I2CTransport;

try (var transport = new I2CTransport(1, 0x40)) {  // bus 1, address 0x40
    // use transport
}
```

All JVM transport methods throw `IOException`. Use try-with-resources (Java), `Closeable.use {}` (Kotlin), or an explicit `finally` block (Groovy) to ensure the I²C file descriptor is closed.

### Error handling

| Condition | Behavior |
|-----------|----------|
| No ACK | Raise `OSError` / return error code |
| Bus timeout | Raise `OSError` / return error code |

---

## SMBus

A strict subset of I²C with optional PEC (Packet Error Code / CRC-8) and reserved-address validation. Use when the chip datasheet specifies SMBus compliance.

**Spec:** `specs/transport_smbus.md`

### Additions over I²C

- **Address validation** — rejects reserved addresses (0x00–0x07, 0x78–0x7F)
- **PEC** — optional CRC-8 (`x⁸ + x² + x + 1`, poly 0x07) appended to writes and verified on reads

### Construction

**Python (MicroPython)**
```python
from periph.transport.smbus_micropython import SMBusTransport

transport = SMBusTransport(i2c, addr=0x40, pec=False)
```

**C++ (Arduino)**
```cpp
#include "SMBusTransport.h"

SMBusTransport transport(Wire, 0x40, /*pec=*/false);
```

---

## SPI

Four-wire full-duplex bus (MOSI, MISO, SCK, CS). Each transport instance owns one CS pin and represents one device.

**Spec:** `specs/transport_spi.md`

### CS management

CS is managed internally — callers never touch it. The transport asserts CS before every transfer and deasserts it after.

### Full-duplex note

SPI is full-duplex: every byte sent has a simultaneous received byte. For `write_read`, the implementation sends `len(data) + n` bytes total and discards the first `len(data)` received bytes (chip response during the command phase).

### Construction

**Python (MicroPython)**
```python
from machine import SPI, Pin
from periph.transport.spi_micropython import SPITransport

spi = SPI(1, baudrate=1_000_000, polarity=0, phase=0)
cs  = Pin(5, Pin.OUT, value=1)
transport = SPITransport(spi, cs)
```

**C++ (Arduino)**
```cpp
#include <SPI.h>
#include "SPITransport.h"

SPITransport transport(SPI, /*cs_pin=*/5, SPISettings(1000000, MSBFIRST, SPI_MODE0));
```

**Linux (Python)**
```python
from periph.transport.spi_linux import SPITransport

transport = SPITransport(bus_num=0, device_num=0, mode=0, max_speed_hz=1_000_000)
```

### Configuration parameters

| Parameter | Description |
|-----------|-------------|
| `baudrate` / `max_speed_hz` | Clock frequency in Hz |
| `polarity` / CPOL | Clock polarity (0 = idle low, 1 = idle high) |
| `phase` / CPHA | Clock phase (0 = sample on first edge, 1 = sample on second edge) |
| `mode` (Linux) | Combined CPOL/CPHA: 0–3 |

---

## NeoPixel (WS2812B)

Single-wire write-only NZR protocol at 800 Kbps. Used for WS2812B-compatible addressable LEDs.

**Spec:** `specs/transport_neopixel.md`  
**Status:** Spec complete; implementation pending.

### SPI encoding

All platforms use SPI bit-encoding: each NeoPixel bit is encoded as 3 SPI bits at 2.4 MHz on MOSI. No platform-specific timing libraries are used.

**Hardware:** The NeoPixel DIN pin must connect to SPI MOSI. SCK, MISO, and CS are unused.

### Bit timing

| Symbol | Duration | Description |
|--------|----------|-------------|
| T0H | 0.4 µs | Logic-0 high |
| T0L | 0.85 µs | Logic-0 low |
| T1H | 0.8 µs | Logic-1 high |
| T1L | 0.45 µs | Logic-1 low |
| RES | ≥ 50 µs | Reset / latch (line low) |

Data is MSB-first per byte. The reset pulse is always appended after the last byte.

### Pixel format

| Variant | Bytes/pixel | Order |
|---------|-------------|-------|
| WS2812B | 3 | GRB |
| SK6812 RGBW | 4 | GRBW |

The transport sends bytes as-is — color ordering is the caller's responsibility.

### Compatible chips

WS2811, WS2812, WS2812B, WS2812S, SK6812, and most "NeoPixel"-branded variants.
