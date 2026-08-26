# UIFlow 2

Blockly custom-block definitions that wrap Periph's MicroPython chip drivers for
[M5Stack UIFlow 2](https://uiflow2.m5stack.com/). Each supported chip gets its own folder under
`python/uiflow/<category>/<chip>/` containing a `<chip>.json` manifest plus one MicroPython file per
block, following the format used by the [UIFlow Block Maker](http://block-maker.m5stack.com/) and the
community [uiflow-custom-block-generator](https://github.com/3110/uiflow-custom-block-generator) tool.

This is source-level integration only — no `.m5b` binaries are committed to the repo, and nothing is
pre-bundled into UIFlow's palette. Anyone can generate and import a chip's blocks into their own project
(see [Using these blocks](#using-these-blocks) below).

> UIFlow 2 is not a fourth Python target alongside MicroPython, CircuitPython, and Linux — see [[Architecture]].
> The generated block code calls the same `periph.connection.<transport>_auto` factories as any other
> MicroPython program; on UIFlow 2 hardware these resolve to the platform's `machine` module.

## Layout

```
python/uiflow/
  <category>/
    <chip>/
      <chip>.json               # category, color, and block/param definitions
      <chip>_init.py            # execute block: opens the connection and constructs the driver
      <chip>_read_<value>.py    # value block(s): return one reading each
```

The manifest is named `<chip>.json`, not `blocks.json` — the generator names its output `.m5b` after the
manifest's filename, so a shared generic name would silently overwrite one chip's output with another's
if you batch-generate more than one into the same directory.

All blocks share the `Periph` category and the `#a6bbcf` color, matching the palette already used by the
Node-RED nodes so Periph-backed tooling looks consistent across integrations.

Each `<chip>_init` block constructs the driver via the matching `_auto` connection factory and stores it
in a module-level global (e.g. `_periph_aht21`) that the chip's other blocks reference. Place the init
block once, before any other block for that chip, in your flow — matching how M5Stack's own device blocks
work.

Value blocks call whichever `*Full`-class getter returns a single value, so each block plugs directly into
a number/string slot elsewhere in the flow rather than returning a dict. Execute blocks (setting a DAC
voltage, writing an LED pixel, writing an expander pin, …) call the matching `*Full`-class setter with its
real arguments. Every wrapped method already exists on the underlying driver in
`python/periph/chips/<category>/<chip>.py` — the blocks add no new logic.

## Supported chips

| Chip | Category | Blocks |
|------|----------|--------|
| [[HX711]] | `adc_dac` | init, tare, set_scale, read_weight, read_raw |
| [[MCP4725]] | `adc_dac` | init, set_voltage, set_raw |
| [[MCP4728]] | `adc_dac` | init, set_voltage, set_raw, set_all |
| **PCF8591** | `adc_dac` | init, read_channel, read_channel_voltage, set_dac_voltage |
| [[RDA5807M]] | `comms` | init, set_frequency, frequency, set_volume, mute, seek |
| **PCF8576** | `display` | init, clear, set_digit |
| [[AHT21]] | `environmental` | init, read_temperature, read_humidity |
| [[BME280]] | `environmental` | init, temperature, pressure, humidity |
| [[BME680]] | `environmental` | init, temperature, pressure, humidity, gas_resistance |
| [[ENS160]] | `gas` | init, read_aqi, read_tvoc, read_eco2 |
| [[NEO-6]] | `gnss` | init, update, latitude, longitude, altitude |
| **DHT11** | `humidity` | init, read_temperature, read_humidity |
| [[MPU6050\|MPU-6050]] | `imu` | init, accel_x/y/z, gyro_x/y/z, temperature, data_ready |
| [[MCP23017]] | `io_expander` | init, set_pin_mode, write_pin, read_pin |
| [[PCF8574]] | `io_expander` | init, set_pin_mode, write_pin, read_pin |
| [[PCF8575]] | `io_expander` | init, set_pin_mode, write_pin, read_pin |
| [[SK6812RGBW]] | `led` | init, fill, set_pixel, show, off |
| [[WS2812B]] | `led` | init, fill, set_pixel, show, off |
| [[APDS9960]] | `light` | init, color_clear/red/green/blue, enable_proximity, proximity |
| [[AS5600]] | `magnetometer` | init, angle, angle_raw, is_magnet_detected/too_strong/too_weak |
| [[24AA02UID]] | `memory` | init, read_uid, read_byte, write_byte |
| [[INA219]] | `power` | init, voltage, shunt_voltage, current, power |
| [[INA226]] | `power` | init, read_voltage, read_current, read_power |
| [[INA3221]] | `power` | init, read_voltage, read_current, read_power (each takes a channel param) |
| [[BMP180]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[BMP280]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[MFRC522]] | `rfid` | init, is_card_present, read_uid |

DHT11 and PCF8591 don't have a dedicated chip page yet — see `specs/humidity/dht11.md` and
`specs/adc_dac/pcf8591.md` in the repo for their reference documentation.

Full source (all 27 chips) is in [`python/uiflow/`](https://github.com/tuhde/Periph/tree/main/python/uiflow).

## Using these blocks

**Option A — UIFlow Block Maker.** Open [block-maker.m5stack.com](http://block-maker.m5stack.com/), create
a block using the same `category`/`color`/`params` as the chip's `<chip>.json`, and paste in the matching
`.py` file's contents for each block's code field.

**Option B — uiflow-custom-block-generator.** Install the generator and point it at a chip's `<chip>.json`
to produce an importable `.m5b` file:

```sh
pip install git+https://github.com/3110/uiflow-custom-block-generator
python -m uiflow_custom_block_generator python/uiflow/environmental/aht21/aht21.json
```

Then import the generated `.m5b` into your UIFlow 2 project via **Extension → Import**.

Either way, the `periph` package must be present on the device's filesystem (or frozen into the firmware)
for the generated blocks to import it at runtime.

Verified end-to-end against the real generator: all 27 manifests produce valid `.m5b` files with matching
block counts, and the generated Blockly/Python codegen correctly wires up each block's params.
