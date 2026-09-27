# RFM9x

**Manufacturer:** HOPERF (built around Semtech SX1276)
**Category:** Comms
**Transports:** SPI
**Datasheet:** `datasheets/comms/RFM9x.pdf`
**Spec:** `specs/comms/rfm9x.md`

## Overview

The RFM95W/96W/97W/98W are low-power LoRa transceiver modules for ultra-long-range, low-power wireless links (up to +20 dBm output, down to −148 dBm sensitivity). Spreading factor (SF), signal bandwidth (BW), and coding rate (CR) trade off data rate, sensitivity, and airtime independently. All four modules share identical pins, register maps, and SPI protocol — they differ only in supported frequency band and, for RFM97W, the maximum spreading factor. This driver covers LoRa mode only (no FSK/OOK).

## Key Parameters

| Part | Frequency Band | Valid Freq Range | Max SF | Sensitivity |
|------|-----------------|-------------------|--------|-------------|
| RFM95W | 868 / 915 MHz (HF) | 862–1020 MHz | 12 | −148 dBm |
| RFM96W | 433 / 470 MHz (LF) | 410–525 MHz | 12 | −148 dBm |
| RFM97W | 868 / 915 MHz (HF) | 862–1020 MHz | 9 | −139 dBm |
| RFM98W | 433 / 470 MHz (LF) | 410–525 MHz | 12 | −148 dBm |

| Parameter | Value |
|-----------|-------|
| Output power | Up to +20 dBm (PA_BOOST) / +14 dBm (RFO) |
| Bandwidths | 7.8–500 kHz (10 settings) |
| Coding rates | 4/5, 4/6, 4/7, 4/8 |
| Max payload | 255 bytes |
| SPI mode | Mode 0 (CPOL=0, CPHA=0), MSB first, CS (NSS) active low |
| SPI max clock | 10 MHz |
| RegVersion | `0x12` (SX1276 silicon) |

## GPIO Pins

| Pin | Direction | Purpose |
|-----|-----------|---------|
| NRESET | Output | Hardware reset — active low. Optional; polling is used if omitted. |
| DIO0 | Input | RxDone / TxDone interrupt. Optional; Full-stage only. |

## Minimal vs Full

- **Minimal** — `send(data)` / `receive(timeout_ms)` at a fixed carrier frequency with sensible defaults: SF7, BW 125 kHz, CR 4/5, explicit header, CRC on, +17 dBm PA_BOOST.
- **Full** — adds `reset()`, `configure()` (SF/BW/CR/CRC), `set_frequency()`, `set_tx_power()` (RFO or PA_BOOST up to +20 dBm), interrupt-driven `receive()` via DIO0, `receive_continuous()` / `read_packet()` / `stop_receive()`, `rssi()` / `last_packet_rssi()` / `last_packet_snr()`, and `sleep()` / `standby()` / `version()`.

## Quick start

**Python (MicroPython)**
```python
from machine import SPI, Pin
from periph.connection.spi_micropython import SPIConnection
from periph.chips.comms.rfm9x import RFM95Minimal

spi = SPI(1, baudrate=5_000_000, polarity=0, phase=0)
cs = Pin(5, Pin.OUT)
connection = SPIConnection(spi, cs)
radio = RFM95Minimal(connection, 868_000_000)

radio.send(b"hello")
pkt = radio.receive(timeout_ms=2000)
```

**C++ (Arduino)**
```cpp
#include <SPI.h>
#include "SPIConnectionArduino.h"
#include "RFM9x.h"

SPIConnectionArduino connection(SPI, /*cs=*/5);
RFM95Minimal radio(connection, 868000000UL);

void setup() {
    SPI.begin();
    radio.begin();
}
void loop() {
    uint8_t buf[64];
    size_t len = sizeof(buf);
    radio.send((const uint8_t*)"hello", 5);
    if (radio.receive(buf, len, 2000)) {
        Serial.write(buf, len);
    }
}
```

**Rust**
```rust
use linux_embedded_hal::SpidevBus;
use periph::chips::comms::Rfm95Minimal;

let mut radio = Rfm95Minimal::new(spi_device, 868_000_000).unwrap();
radio.send(b"hello").unwrap();
let pkt = radio.receive(2000).unwrap();
```

**Go**
```go
connection, _ := connection.NewSPIConnection(0, 0, 0, 5_000_000, nil, nil)
radio, _ := comms.NewRFM95Minimal(connection, 868_000_000)
radio.Send([]byte("hello"))
pkt, _ := radio.Receive(2000)
fmt.Println(pkt)
```

**JVM (Java)**
```java
//DEPS it.uhde:periph-java:1.0-SNAPSHOT
import it.uhde.periph.connection.SPIConnection;
import it.uhde.periph.chips.comms.Rfm95Minimal;

var connection = new SPIConnection(0, 0);
var radio = new Rfm95Minimal(connection, 868_000_000L);
radio.send("hello".getBytes());
byte[] pkt = radio.receive(2000);
connection.close();
```

**Node.js**
```js
const { SPIConnection } = require('periph/src/connection/spi');
const { RFM95Minimal } = require('periph/src/chips/comms/rfm9x');

const connection = new SPIConnection(0, 0, { mode: 0, maxSpeedHz: 5_000_000 });
const radio = new RFM95Minimal(connection, 868_000_000);

(async () => {
    await radio.init();
    await radio.send(Buffer.from('hello'));
    const pkt = await radio.receive(2000);
    console.log(pkt);
    await connection.close();
})();
```

## Node-RED

Node `periph-rfm9x` (package `node-red-contrib-periph-comms`) wraps the Full driver: a config panel exposes SPI bus/CS, variant, frequency, SF, bandwidth, coding rate, TX power, and CRC. Input `msg.payload.command` selects `send`, `receive`, or `frequency`; `receive` replies with `{ data, rssi, snr }`.

## Sigrok decoder

Decoder `rfm9x` (`sigrok/rfm9x/`) stacks on the `spi` decoder and annotates the address byte, named registers, and LoRa mode-change sequence. See [[Sigrok]] for installing and running decoders in PulseView / sigrok-cli.

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
