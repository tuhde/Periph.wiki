# Connections

All connections expose the same three-method interface:

| Operation | Parameters | Returns | Notes |
|-----------|------------|---------|-------|
| `write` | `data: bytes` | — | Send bytes to the device |
| `read` | `n: int` | `bytes` | Receive n bytes |
| `write_read` | `data: bytes, n: int` | `bytes` | Write then read (repeated start / CS hold) |

Chip drivers use only these three methods — the connection is the only thing that changes between platforms.

---

## I²C

Two-wire bus (SDA + SCL). Multiple devices share the bus, addressed by 7-bit address.

**Spec:** `specs/transport_i2c.md`

### Implementations

| Platform | Class | Import path |
|----------|-------|-------------|
| MicroPython | `I2CConnection` | `periph.connection.i2c_micropython` |
| CircuitPython | `I2CConnection` | `periph.connection.i2c_circuitpython` |
| Linux kernel | `I2CConnection` | `periph.connection.i2c_linux` |
| Arduino | `I2CConnection` | `I2CConnection.h` |
| Linux GCC | `I2CConnectionLinux` | `I2CConnectionLinux.h` |
| Zephyr RTOS | `I2CConnectionZephyr` | `I2CConnectionZephyr.h` |
| ESP-IDF | `I2CConnectionESPIDF` | `I2CConnectionESPIDF.h` |
| Raspberry Pi Pico SDK | `I2CConnectionPicoSDK` | `I2CConnectionPicoSDK.h` |
| STM32Cube (NUCLEO-F411RE) | `I2CConnectionSTM32Cube` | `I2CConnectionSTM32Cube.h` |
| Node.js | `I2CConnection` | `periph/src/connection/i2c` |
| Rust | generic over `embedded-hal::i2c::I2c` | any `embedded-hal` impl |
| JVM (Java / Kotlin / Groovy) | `I2CConnection` | `it.uhde.periph.connection.I2CConnection` |

**STM32Cube:** `I2CConnectionSTM32Cube(&hi2c1, addr)` wraps an `I2C_HandleTypeDef*` that the caller has already initialised (clock, pins, `HAL_I2C_Init()`). The blocking HAL has no repeated-START primitive, so `write_read` issues a STOP/START between the write and read phases. HAL status is not returned through the `Connection` interface; it is recorded and available through `last_status()` and `error_count()`.

### Construction

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.connection.i2c_micropython import I2CConnection

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
connection = I2CConnection(i2c, 0x40)
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"

Wire.begin(8, 9, 400000);
I2CConnection connection(Wire, 0x40);
```

**Linux (Python)**
```python
from periph.connection.i2c_linux import I2CConnection

connection = I2CConnection(bus=1, addr=0x40)  # /dev/i2c-1
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
// Pass dev directly to the chip constructor
```

**JVM (Java)**
```java
import it.uhde.periph.connection.I2CConnection;

try (var connection = new I2CConnection(1, 0x40)) {  // /dev/i2c-1, addr 0x40
    // use connection
}
```

All JVM connection methods throw `IOException`. Use try-with-resources (Java), `Closeable.use {}` (Kotlin), or an explicit `finally` block (Groovy) to ensure the I²C file descriptor is closed.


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
from periph.connection.smbus_micropython import SMBusConnection

connection = SMBusConnection(i2c, addr=0x40, pec=False)
```

**C++ (Arduino)**
```cpp
#include "SMBusConnection.h"

SMBusConnection connection(Wire, 0x40, /*pec=*/false);
```

---

## SPI

Four-wire full-duplex bus (MOSI, MISO, SCK, CS). Each connection instance owns one CS pin and represents one device.

**Spec:** `specs/transport_spi.md`

### CS management

CS is managed internally — callers never touch it. The connection asserts CS before every transfer and deasserts it after.

### Full-duplex note

SPI is full-duplex: every byte sent has a simultaneous received byte. For `write_read`, the implementation sends `len(data) + n` bytes total and discards the first `len(data)` received bytes (chip response during the command phase).

### Construction

**Python (MicroPython)**
```python
from machine import SPI, Pin
from periph.connection.spi_micropython import SPIConnection

spi = SPI(1, baudrate=1_000_000, polarity=0, phase=0)
cs  = Pin(5, Pin.OUT, value=1)
connection = SPIConnection(spi, cs)
```

**C++ (Arduino)**
```cpp
#include <SPI.h>
#include "SPIConnection.h"

SPIConnection connection(SPI, /*cs_pin=*/5, SPISettings(1000000, MSBFIRST, SPI_MODE0));
```

**Linux (Python)**
```python
from periph.connection.spi_linux import SPIConnection

connection = SPIConnection(bus_num=0, device_num=0, mode=0, max_speed_hz=1_000_000)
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

### SPI encoding

All platforms use SPI bit-encoding: each NeoPixel bit is encoded as 3 SPI bits at 2.4 MHz on MOSI. No platform-specific timing libraries are used.

**STM32Cube exception:** on the NUCLEO-F411RE, SPI1 sits on the 100 MHz APB2 clock and cannot produce 2.4 MHz, so the STM32Cube examples run it at 100 MHz / 32 = 3.125 MHz, the nearest rate. Bit timing and the reset pad are therefore slightly off the datasheet values and unverified on hardware.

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

The connection sends bytes as-is — color ordering is the caller's responsibility.

### Compatible chips

WS2811, WS2812, WS2812B, WS2812S, SK6812, and most "NeoPixel"-branded variants.

---

## UART

Two-wire asynchronous serial transport (TX, RX). Each connection instance represents one remote device. Used when a chip datasheet specifies UART as a supported interface.

**Spec:** `specs/transport_uart.md`

### RS-485 variant

RS-485 is a differential-signalling variant of UART that supports multi-point buses. Pass a DE (direction-enable) pin at construction to activate RS-485 mode — the connection asserts DE before transmitting and deasserts it only after the TX buffer is confirmed empty. The `write`, `read`, and `write_read` interface is identical in both modes.

DE polarity is active-high on all platforms. The connection tries kernel-level RS-485 mode first (`TIOCSRS485` / `serial.rs485`) and falls back to GPIO toggling when the kernel driver does not support it.

### Implementations

| Platform | Class | Import / include |
|----------|-------|-----------------|
| MicroPython | `UARTConnection` | `periph.connection.uart_micropython` |
| CircuitPython | `UARTConnection` | `periph.connection.uart_circuitpython` |
| Linux (Python) | `UARTConnection` | `periph.connection.uart_linux` |
| Arduino | `UARTConnection` | `UARTConnection.h` |
| Linux GCC | `UARTConnectionLinux` | `UARTConnectionLinux.h` |
| Zephyr RTOS | `UARTConnectionZephyr` | `UARTConnectionZephyr.h` |
| ESP-IDF | `UARTConnectionESPIDF` | `UARTConnectionESPIDF.h` |
| Raspberry Pi Pico SDK | `UARTConnectionPicoSDK` | `UARTConnectionPicoSDK.h` |
| STM32Cube (NUCLEO-F411RE) | `UARTConnectionSTM32Cube` | `UARTConnectionSTM32Cube.h` |
| Node.js | `UARTConnection` | `periph/src/connection/uart` |
| Rust | generic over `embedded_io::Read + Write` | any `embedded-io` impl |
| JVM (Java / Kotlin / Groovy) | `UARTConnection` | `it.uhde.periph.connection.UARTConnection` |

### Construction

**Python (Linux)**
```python
from periph.connection.uart_linux import UARTConnection

connection = UARTConnection('/dev/ttyS0', baudrate=9600)
```

**Python (MicroPython)**
```python
from machine import UART, Pin
from periph.connection.uart_micropython import UARTConnection

uart = UART(1, baudrate=9600, tx=Pin(4), rx=Pin(5), timeout=1000)
connection = UARTConnection(uart, baudrate=9600)
```

**C++ (Arduino)**
```cpp
#include "UARTConnection.h"

Serial1.begin(9600);
Serial1.setTimeout(1000);
UARTConnection connection(Serial1);
```

**C++ (Linux GCC)**
```cpp
#include "UARTConnectionLinux.h"

UARTConnectionLinux connection("/dev/ttyS0", 9600);
```

**Node.js**
```js
const { UARTConnection } = require('periph/src/connection/uart');

const connection = new UARTConnection('/dev/ttyS0', { baudRate: 9600 });
await connection.open();
```

**Rust (Linux)**
```rust
use periph::connection::uart_linux::LinuxUart;

let uart = LinuxUart::open("/dev/ttyS0", 9600)?;
// pass uart to any chip driver generic over embedded_io::Read + Write
```

**JVM (Java)**
```java
import it.uhde.periph.connection.UARTConnection;

try (var connection = new UARTConnection("/dev/ttyS0", 9600, 8, 1.0, 'N', 1000, -1)) {
    // use connection
}
```

### Configuration parameters

| Parameter | Platforms | Default | Description |
|-----------|-----------|---------|-------------|
| `port` / `path` | Linux, Node.js, JVM | — | Serial device path (e.g. `/dev/ttyS0`) |
| `baudrate` / `baudRate` | all | 9600 | Baud rate |
| `data_bits` / `dataBits` | Linux, JVM | 8 | Data bits (5–8) |
| `stop_bits` / `stopBits` | Linux, JVM | 1 | Stop bits (1, 1.5, or 2) |
| `parity` | Linux, JVM | `'N'` | `'N'` none, `'E'` even, `'O'` odd |
| `timeout_s` / `timeoutMs` | Linux, JVM | 1.0 s / 1000 ms | Read timeout |
| `de_pin` / `de_pin_num` / `dePinNum` / `de_gpio` | all | `None` / `-1` / `null` | RS-485 DE pin; enables RS-485 mode when set. Node.js takes `{chip, line}` (`de_gpio`) rather than a single pin number. |

For embedded platforms (MicroPython, CircuitPython, Arduino, Zephyr, Rust), the caller constructs and configures the UART peripheral before passing it to the connection.

### Error handling

| Condition | Behavior |
|-----------|----------|
| Read timeout | Raise `OSError` / throw `IOException` / return error |
| Write failure | Raise `OSError` / throw `IOException` / return error |

## Character LCD (CharLcdConnection)

The link to HD44780-style character LCD controllers ([[HD44780]], and [[ST7032]] over its I²C link). Unlike the other connections it does not move byte strings: it delivers **one instruction or data byte** (selected by RS) and owns nibble splitting, E strobes, I²C control bytes, the 4-bit reset sequence, the backlight and the delays. It is write-only.

**Spec:** `specs/transport_charlcd.md`

| Operation | Parameters | Notes |
|-----------|------------|-------|
| `write` | `value, rs` | `rs` false = instruction, true = data; does not wait for execution |
| `reset_interface` | — | power-up wait and interface-width synchronisation |
| `interface_bits` | — | 4 or 8 |
| `set_backlight` | `on` | ignored without a backlight line |
| `delay_us` / `delay_ms` | `n` | used by the chip driver for execution times |

| Link | Python | C++ / JVM | Node.js | Rust | Go |
|------|--------|-----------|---------|------|----|
| PCF8574 I²C backpack | `charlcd_pcf8574.PCF8574CharLcdConnection` | `PCF8574CharLcdConnection` | `charlcd_pcf8574` | `Pcf8574CharLcd` | `NewPCF8574CharLcdConnection` |
| 4-bit parallel GPIO | `charlcd_parallel.ParallelCharLcdConnection` | `ParallelCharLcdConnection` | `charlcd_parallel` | `ParallelCharLcd` | `NewParallelCharLcdConnection` |
| Native I²C (AiP31068, RW1063) | `charlcd_i2c.I2CCharLcdConnection` | `I2CCharLcdConnection` | `charlcd_i2c` | `I2cCharLcd` | `NewI2CCharLcdConnection` |
| Unit-test mock | `charlcd_mock.CharLcdConnectionMock` | `CharLcdConnectionMock` | `charlcd_mock` | `CharLcdMock` | `NewCharLcdMock` |

The backpack and native links wrap an ordinary I²C connection; the parallel link takes output pins. Tie R/W to GND on parallel wiring.

```python
from periph.connection.i2c_linux import I2CConnection
from periph.connection.charlcd_pcf8574 import PCF8574CharLcdConnection

connection = PCF8574CharLcdConnection(I2CConnection(1, 0x27))
```

---

## Hardware enable (EN) pin and polarity

Every connection can own an optional enable pin (`en_pin` / `enPin`): `conn.enable()` asserts it and resumes bus access, `conn.disable()` de-asserts it and gates all reads and writes. Chips differ in the pin's polarity — VL53L0X `XSHUT` and DRV2605 `EN` are active-high, DS1881 `CE` is active-low — so the polarity is configurable. The default is active-high.

| Language | Active-low EN pin |
|----------|-------------------|
| Python | `I2CConnection(bus=1, addr=0x28, en_pin=pin, en_active_high=False)` |
| C++ | last constructor argument: `bool enActiveHigh` (`false` = active-low) |
| Node.js | last constructor argument `enActiveHigh` (`options.enActiveHigh` for SPI/UART/SiPo) |
| Java / Kotlin / Groovy | `conn.setEnActiveHigh(false)` right after construction |
| Go | `conn.SetEnActiveHigh(false)` right after construction |
| Rust | drive the pin yourself with `embedded_hal::digital::OutputPin` (`set_low()` / `set_high()`) |

The software gate is unaffected by polarity; `is_enabled()` always reports whether bus access is open.
