# Sigrok

Every chip and transport in this repo that talks a sniffable bus (I²C, SPI, UART, or raw logic/single-wire timing) has a matching [sigrok](https://sigrok.org) protocol decoder in `sigrok/<chip>/`. A decoder doesn't capture anything itself — it sits on top of a logic-analyzer capture (or a built-in sigrok decoder) and turns raw bus traffic into labeled annotations: register names, decoded field values, and computed measurements in SI units.

This page covers how to load and use these decoders in both PulseView (GUI) and sigrok-cli. For how a decoder is *implemented*, see `AGENTS.md` in the repo root.

## Decoder stacking

sigrok decoders compose in layers. Each decoder declares an `inputs` type it consumes and an `outputs` type it produces; you build a stack by chaining decoders whose input/output types match, starting from the raw capture:

```
raw channels → i2c (built into sigrok) → ina226        → annotations
raw channels → spi (built into sigrok) → mcp2515        → annotations
raw channels → uart (built into sigrok) → neo6          → annotations
raw channels → logic (raw)              → hx711          → annotations
raw channels → neopixel (this repo)     → ws2812b        → annotations
                                         → sk6812rgbw     → annotations
raw channels → logic (raw)              → sipo (this repo) → tpic6b595 → annotations
```

Most decoders in this repo stack directly on the built-in `i2c` or `spi` decoder. A few are different:

- **`neo6`** stacks on the built-in `uart` decoder (the NEO-6 speaks NMEA/UBX over a serial line).
- **`hx710a`, `hx710b`, `hx711`, `dhtxx`** decode raw `logic` channels directly — each uses a custom
  clock/data or single-wire bit-timing protocol, not I²C or SPI.
- **`hub75`** decodes the raw `logic` lines of an RGB LED matrix panel (`clk`, `lat`, `oe`, optionally the six
  data and five address lines) and reconstructs the pixel levels from the on-times; it is a transport decoder
  for [[HUB75-Panel]].
- **`neopixel`** also decodes raw `logic` channels (single-wire NZR bit timing) and outputs a `neopixel`
  byte stream. `ws2812b`, `sk6812rgbw`, and `ws2814` then stack on top of *that* — a three-level stack for
  LED captures.
- **`sipo`** likewise decodes raw `logic` channels (generic serial-in/parallel-out clock/data/latch timing)
  and `tpic6b595` stacks on top of it — the same two-level pattern as `neopixel`.
- **`dhtxx`** is a shared single-wire decoder for the whole DHT-family; [[DHT11]] stacks on it (analogous to
  `neopixel`/`sipo`) rather than having its own base-level decoder.

## Available decoders

| Decoder | Stacks on | Chip |
|---|---|---|
| `24aa02uid` | `i2c` | [[24AA02UID]] |
| `ad7705` | `spi` | [[AD7705]] |
| `ad7706` | `spi` | [[AD7706]] |
| `ade7953` | `i2c` | [[ADE7953]] |
| `adxl345` | `i2c` | [[ADXL345]] |
| `adxl362` | `spi` | [[ADXL362]] |
| `aht21` | `i2c` | [[AHT21]] |
| `apa102` | `spi` | [[APA102]] |
| `apds9930` | `i2c` | [[APDS-9930]] |
| `apds9960` | `i2c` | [[APDS9960]] |
| `as5600` | `i2c` | [[AS5600]] |
| `bme280` | `i2c` | [[BME280]] |
| `bme680` | `i2c` | [[BME680]] |
| `bmp085` | `i2c` | [[BMP085]] |
| `bmp180` | `i2c` | [[BMP180]] |
| `bmp280` | `i2c` | [[BMP280]] |
| `bmp384` | `i2c` | [[BMP384]] |
| `bmp581` | `i2c` | [[BMP581]] |
| `dhtxx` | `logic` (raw) | shared single-wire decoder used by [[DHT11]]; not chip-specific by itself |
| `ens160` | `i2c` | [[ENS160]] |
| `hmc5883l` | `i2c` | [[HMC5883L]] |
| `hub75` | `logic` (raw) | HUB75 transport, used by [[HUB75-Panel]] |
| `hx710a` | `logic` (raw) | [[HX710A]] |
| `hx710b` | `logic` (raw) | [[HX710B]] |
| `hx711` | `logic` (raw) | [[HX711]] |
| `ina219` | `i2c` | [[INA219]] |
| `ina226` | `i2c` | [[INA226]] |
| `ina3221` | `i2c` | [[INA3221]] |
| `l3g4200d` | `i2c` | [[L3G4200D]] — decoder source lives at `sigrok/gyroscope/l3g4200d/`, not flat under `sigrok/` like every other decoder; point your search path at `sigrok/gyroscope/` to load it |
| `l3gd20h` | `i2c` or `spi` | [[L3GD20H]] |
| `lps22df` | `i2c` | [[LPS22DF]] |
| `lps28dfw` | `i2c` | [[LPS28DFW]] |
| `lps33hw` | `i2c` | [[LPS33HW]] |
| `mcp23017` | `i2c` | [[MCP23017]] |
| `mcp2515` | `spi` | [[MCP2515]] |
| `mcp4725` | `i2c` | [[MCP4725]] |
| `mcp4728` | `i2c` | [[MCP4728]] |
| `mfrc522` | `spi` | [[MFRC522]] |
| `mpr121` | `i2c` | [[MPR121]] |
| `mpu6050` | `i2c` | [[MPU6050\|MPU-6050]] |
| `mpu9250` | `i2c` | [[MPU9250\|MPU-9250]] |
| `mpu9255` | `i2c` | [[MPU9255\|MPU-9255]] |
| `neo6` | `uart` | [[NEO-6]] |
| `neopixel` | `logic` (raw) | bit-timing decoder shared by `ws2812b` / `sk6812rgbw` / `ws2814`; not chip-specific |
| `pcf8574` | `i2c` | [[PCF8574]] |
| `pcf8575` | `i2c` | [[PCF8575]] |
| `pcf8576` | `i2c` | [[PCF8576]] |
| `pcf8591` | `i2c` | [[PCF8591]] |
| `rda5807m` | `i2c` | [[RDA5807M]] |
| `rfm9x` | `spi` | [[RFM9x]] |
| `sipo` | `logic` (raw) | generic shift-register bit-timing decoder shared by `tpic6b595`; not chip-specific |
| `sk6812rgbw` | `neopixel` | [[SK6812RGBW]] |
| `tpic6b595` | `sipo` | [[TPIC6B595]] |
| `ws2812b` | `neopixel` | [[WS2812B]] |
| `ws2814` | `neopixel` | [[WS2814]] |

Every chip with a spec has a matching decoder — there are currently no gaps.

## Annotations

Every decoder in this repo organizes its annotations into up to four rows, always in this order (a row is omitted if the decoder has nothing for it — see `specs/sigrok_annotations.md` for the full convention):

| Row | Contents |
|---|---|
| **Data** | One annotation per register write/read (or per pixel/message/bit/byte, for the transport-level decoders), with the register name and decoded value — e.g. `Bus 0x1F40 = 2000.00 mV (2.0000 V)`. Some decoders split this into named sub-rows where the protocol has natural substructure (e.g. `Bits`/`Bytes`/`Resets` for NeoPixel). |
| **Status** | Discrete state/flag content split out of Data so it can be scanned as its own timeline — chip mode, ready/busy, error/overflow flags — on decoders where that's meaningful (not every chip has one). |
| **Timing** | Start/end (or single-span) markers backing this chip's HIL-conformance timing checks (see the [[Testing]] page) — e.g. a wake-from-power-down or measurement-trigger marker. Only present on chips with at least one conformance-checked timing constraint. |
| **Warnings** | Malformed transactions: unknown register addresses, wrong read/write lengths, invalid protocol sequences |

Each annotation carries multiple strings ordered longest to shortest (three for Data/Status, two or more for Warnings, exactly three for Timing markers); sigrok picks whichever fits the available pixel width, so a narrow zoom level might show a 2–8 character abbreviation where a wider one shows the full decoded text. Zoom in on a transaction (or widen the row) to see the full text, or hover over an annotation block for a tooltip. Timing-row markers are the one exception: their longest string always contains a fixed `check_name` token (matched by the conformance checker), so what shrinks at narrow zoom is the human-readable description around that token, not the token itself.

### Machine-readable output

Besides annotations, every decoder also registers sigrok's `OUTPUT_PYTHON` output and emits `(kind, value)` tuples mirroring its Data/Status annotations, so scripts and stacked decoders don't have to scrape annotation text. Register-addressed I²C chips emit `('REG_READ' | 'REG_WRITE', (register, bytes))` for each transaction (plus chip-specific kinds such as `'STATUS'`); SPI chips with a chip-select frame emit `('SPI_TRANSFER', (mosi_bytes, miso_bytes))`; transport-level decoders emit their natural units (`'PIXEL'`, `'LATCH'`, `'CONVERSION'`, `'NMEA'`, `'UBX'`, ...).

## Installing decoders

Neither PulseView nor sigrok-cli ship these decoders — both need to be told where to find `sigrok/<chip>/` in a checkout of this repo. There's no packaging step; point the tool directly at the `sigrok/` directory.

### PulseView (GUI)

1. **Preferences → Decoders** → add the absolute path to this repo's `sigrok/` directory to the search paths list, then restart PulseView.
2. Open a capture — either **File → Open** on a real `.sr` file, or one of the sessions committed under `sigrok/tests/<chip>/` in this repo, or start a live capture from **Device**.
3. Add the base decoder first via the **Decoders** menu (the "+" icon): search for `I2C`, `SPI`, `UART`, or leave raw channels as `Logic` (for `hx711`/`hx710a`/`hx710b`/`dhtxx`/`neopixel`/`sipo` captures), and assign the SCL/SDA (or MOSI/MISO/CLK/CS, or TX/RX, or data-line) channels.
4. Add the chip decoder: search for it by name (e.g. `INA226`) — PulseView offers to stack it on the matching row automatically. For the LED chips, add `NeoPixel` first, then stack `WS2812B`, `SK6812RGBW`, or `WS2814` on top of it. For TPIC6B595, add `SIPO` first, then stack `TPIC6B595` on top of it.
5. Decoded transactions appear as colored blocks in a new row under the decoder they stack on. Right-click a row to toggle visibility of individual annotation classes (e.g. hide `Warnings`) or to export its annotations to a text file for analysis outside PulseView.

### sigrok-cli

Pass `--protocol-decoder-path` pointing at the repo's `sigrok/` directory, then `-P` to build the decoder stack as a comma-separated chain (colon-separated `key=value` pairs assign options to the decoder immediately before them), and `-A` to pick which decoder's annotations to print.

I²C-stacked chip, replayed from a captured test session:

```sh
sigrok-cli --input-file sigrok/tests/mcp23017/MCP23017-Test.sr \
  --protocol-decoder-path sigrok/ \
  -P i2c,mcp23017 \
  -A mcp23017
```

Restrict output to one annotation row (drop `Warnings`):

```sh
-A mcp23017=data
```

UART-stacked chip:

```sh
sigrok-cli --input-file "sigrok/tests/neo-6m/NEO-6M no fix.sr" \
  --protocol-decoder-path sigrok/ \
  -P uart:baudrate=9600,neo6 \
  -A neo6
```

Three-level NeoPixel stack:

```sh
sigrok-cli --input-file capture.sr \
  --protocol-decoder-path sigrok/ \
  -P neopixel,ws2812b \
  -A ws2812b
```

Live capture from a logic analyzer, assigning channels explicitly to the `i2c` decoder's options:

```sh
sigrok-cli --driver fx2lafw --continuous \
  --channels 0=SDA,1=SCL \
  --protocol-decoder-path sigrok/ \
  -P i2c:sda=SDA:scl=SCL,ina226 \
  -A ina226
```

## Verifying against captured sessions

`sigrok/tests/<chip>/` holds one `.sr` session per chip, captured from real hardware. There's no automated runner — open the session in PulseView (or replay it with sigrok-cli as above) with the decoder loaded, and confirm the annotations match the expected register values. See the [[Testing]] page's Sigrok decoders section for the manual verification checklist.
