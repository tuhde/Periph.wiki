# Sigrok

Every chip and transport in this repo that talks a sniffable bus (I²C, UART, or raw single-wire timing) has a matching [sigrok](https://sigrok.org) protocol decoder in `sigrok/<chip>/`. A decoder doesn't capture anything itself — it sits on top of a logic-analyzer capture (or a built-in sigrok decoder) and turns raw bus traffic into labeled annotations: register names, decoded field values, and computed measurements in SI units.

This page covers how to load and use these decoders in both PulseView (GUI) and sigrok-cli. For how a decoder is *implemented*, see `AGENTS.md` in the repo root.

## Decoder stacking

sigrok decoders compose in layers. Each decoder declares an `inputs` type it consumes and an `outputs` type it produces; you build a stack by chaining decoders whose input/output types match, starting from the raw capture:

```
raw channels → i2c (built into sigrok) → ina226        → annotations
raw channels → uart (built into sigrok) → neo6          → annotations
raw channels → neopixel (this repo)     → ws2812b        → annotations
                                         → sk6812rgbw     → annotations
```

Most decoders in this repo stack directly on the built-in `i2c` decoder. A few are different:

- **`neo6`** stacks on the built-in `uart` decoder (the NEO-6 speaks NMEA/UBX over a serial line).
- **`hx711`** decodes raw `logic` channels directly — HX711 uses a custom 2-wire clock/data protocol, not I²C.
- **`neopixel`** also decodes raw `logic` channels (single-wire NZR bit timing) and outputs a `neopixel` byte stream. `ws2812b` and `sk6812rgbw` then stack on top of *that* — a three-level stack for LED captures.

## Available decoders

| Decoder | Stacks on | Chip |
|---|---|---|
| `24aa02uid` | `i2c` | [[24AA02UID]] |
| `aht21` | `i2c` | [[AHT21]] |
| `apds9960` | `i2c` | [[APDS9960]] |
| `as5600` | `i2c` | [[AS5600]] |
| `bme280` | `i2c` | [[BME280]] |
| `bme680` | `i2c` | [[BME680]] |
| `bmp180` | `i2c` | [[BMP180]] |
| `bmp280` | `i2c` | [[BMP280]] |
| `ens160` | `i2c` | [[ENS160]] |
| `hx711` | `logic` (raw) | [[HX711]] |
| `ina219` | `i2c` | [[INA219]] |
| `ina226` | `i2c` | [[INA226]] |
| `ina3221` | `i2c` | [[INA3221]] |
| `mcp23017` | `i2c` | [[MCP23017]] |
| `mcp4725` | `i2c` | [[MCP4725]] |
| `mcp4728` | `i2c` | [[MCP4728]] |
| `mpu6050` | `i2c` | [[MPU-6050]] |
| `neo6` | `uart` | [[NEO-6]] |
| `neopixel` | `logic` (raw) | bit-timing decoder shared by `ws2812b` / `sk6812rgbw`; not chip-specific |
| `pcf8574` | `i2c` | [[PCF8574]] |
| `pcf8575` | `i2c` | [[PCF8575]] |
| `pcf8576` | `i2c` | PCF8576 (40×4 LCD driver) |
| `sk6812rgbw` | `neopixel` | [[SK6812RGBW]] |
| `ws2812b` | `neopixel` | [[WS2812B]] |

## Annotations

Every decoder in this repo organizes its annotations into up to four rows, always in this order (a row is omitted if the decoder has nothing for it — see `specs/sigrok_annotations.md` for the full convention):

| Row | Contents |
|---|---|
| **Data** | One annotation per register write/read (or per pixel/message/bit/byte, for the transport-level decoders), with the register name and decoded value — e.g. `Bus 0x1F40 = 2000.00 mV (2.0000 V)`. Some decoders split this into named sub-rows where the protocol has natural substructure (e.g. `Bits`/`Bytes`/`Resets` for NeoPixel). |
| **Status** | Discrete state/flag content split out of Data so it can be scanned as its own timeline — chip mode, ready/busy, error/overflow flags — on decoders where that's meaningful (not every chip has one). |
| **Timing** | Start/end (or single-span) markers backing this chip's HIL-conformance timing checks (see the [[Testing]] page) — e.g. a wake-from-power-down or measurement-trigger marker. Only present on chips with at least one conformance-checked timing constraint. |
| **Warnings** | Malformed transactions: unknown register addresses, wrong read/write lengths, invalid protocol sequences |

Each annotation carries multiple strings ordered longest to shortest (three or more, for Data/Status/Warnings); sigrok picks whichever fits the available pixel width, so a narrow zoom level might show a 2–8 character abbreviation where a wider one shows the full decoded text. Zoom in on a transaction (or widen the row) to see the full text, or hover over an annotation block for a tooltip. Timing-row markers are the one exception: their longest string always contains a fixed `check_name` token (matched by the conformance checker), so what shrinks at narrow zoom is the human-readable description around that token, not the token itself.

## Installing decoders

Neither PulseView nor sigrok-cli ship these decoders — both need to be told where to find `sigrok/<chip>/` in a checkout of this repo. There's no packaging step; point the tool directly at the `sigrok/` directory.

### PulseView (GUI)

1. **Preferences → Decoders** → add the absolute path to this repo's `sigrok/` directory to the search paths list, then restart PulseView.
2. Open a capture — either **File → Open** on a real `.sr` file, or one of the sessions committed under `sigrok/tests/<chip>/` in this repo, or start a live capture from **Device**.
3. Add the base decoder first via the **Decoders** menu (the "+" icon): search for `I2C`, `UART`, or leave raw channels as `Logic` (for `hx711`/`neopixel` captures), and assign the SCL/SDA (or TX/RX, or data-line) channels.
4. Add the chip decoder: search for it by name (e.g. `INA226`) — PulseView offers to stack it on the matching row automatically. For the LED chips, add `NeoPixel` first, then stack `WS2812B` or `SK6812RGBW` on top of it.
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
