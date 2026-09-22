# UIFlow 2

Native custom-block definitions (`.m5b2`) for the current [M5Stack UIFlow 2](https://uiflow2.m5stack.com/)
web IDE. Each supported chip gets its own folder under `python/uiflow2/<category>/<chip>/` containing a
`<Chip>.py` wrapper class and a `<Chip>.m5b2` — the file exported from the UiFlow 2 Block Designer.

> **Not the same format as UIFlow 1.** M5Stack's older UIFlow 1 app used a JSON-manifest-plus-generator
> format, `.m5b`, produced by the community `uiflow-custom-block-generator` tool — see [[UIFlow-1]]. The
> two formats don't interoperate: a `.m5b2` does not work in UIFlow 1 and a `.m5b` does not work in the
> current UIFlow 2 app. Both are mandatory, non-optional deliverables for every chip — this repo used to
> ship only `.m5b` under a single `python/uiflow/` directory mislabeled "UIFlow 2 blocks"; that content is
> actually UIFlow 1 and now lives at `python/uiflow1/`.

> UIFlow 2 is not a fourth Python target alongside MicroPython, CircuitPython, and Linux — see [[Architecture]].
> The wrapper class calls the same `periph.connection.<transport>_auto` factories as any other MicroPython
> program; on UIFlow 2 hardware these resolve to the platform's `machine` module.

## Why there's no generator

Unlike `.m5b`, there is no official or community generator for `.m5b2`, and this repo doesn't build one. The
format (`version: "alpha2"`) is undocumented by M5Stack — a wrapper class with YAML-in-docstring annotations
is written by hand, pasted into the real UiFlow 2 web IDE's Block Designer, and the Designer's own export is
what gets committed. `python/uiflow2/environmental/aht21/AHT21.{py,m5b2}` is a **verified real export** used
as the template for every other chip; the reverse-engineering notes, the full format spec, and the workflow
for adding a new chip's `.m5b2` are in
[`python/uiflow2/UIFLOW2_BLOCKS.md`](https://github.com/tuhde/Periph/blob/main/python/uiflow2/UIFLOW2_BLOCKS.md) —
read that before authoring a new chip's wrapper class.

## Layout

```
python/uiflow2/
  UIFLOW2_BLOCKS.md            # full format spec + workflow (read this before adding a chip)
  <category>/
    <chip>/
      <Chip>.py                 # wrapper class: return-type annotations decide block type,
                                 # YAML docstrings supply labels/params
      <Chip>.m5b2                # exported from the UiFlow 2 Block Designer, committed as-is
```

`<Chip>.py` is not the Periph driver — it's a thin wrapper around the chip's `*Full` class from
`python/periph/chips/<category>/<chip>.py`, analogous to `python/uiflow1/`'s `<chip>_init.py` block files.
Return-type annotations on its methods (`-> float`, `-> int`, `-> bool`, or none) decide whether UiFlow 2
generates a value block or a statement block, so the wrapper adds annotations the underlying driver methods
don't have. Methods prefixed with `_` (other than `__init__`) are ignored and produce no blocks.

All blocks use the shared `#C084FC` color, matching UIFlow 1 and the Node-RED nodes. Every chip's blocks
land under the generic `Custom` toolbox category in the UiFlow 2 app — there is currently no known way to
give a chip its own category the way UIFlow 1's manifests do (see `UIFLOW2_BLOCKS.md` §7).

## Supported chips

| Chip | Category | Blocks |
|------|----------|--------|
| [[ADXL345]] | `accelerometer` | init, x, y, z |
| [[ADXL362]] | `accelerometer` | init, x, y, z, temperature, awake, set_range, soft_reset |
| [[AD7705]] | `adc_dac` | init, configure, read_raw, read_voltage, self_calibrate, system_calibrate_zero/full, get/set_offset_calibration, get/set_gain_calibration, standby, wakeup, reset |
| [[AD7706]] | `adc_dac` | init, configure, read_raw, read_voltage, self_calibrate, system_calibrate_zero/full, get/set_offset_calibration, get/set_gain_calibration, standby, wakeup, reset |
| [[HX710A]] | `adc_dac` | init, is_ready, read_raw, set_rate, read_average, tare, get_offset, set_scale, get_scale, read_weight, read_temperature_raw, power_down, power_up |
| [[HX710B]] | `adc_dac` | init, is_ready, read_raw, set_rate, read_average, tare, get_offset, set_scale, get_scale, read_weight, read_supply_diff_raw, power_down, power_up |
| [[HX711]] | `adc_dac` | init, tare, set_scale, read_weight, read_raw |
| [[MCP4725]] | `adc_dac` | init, set_voltage, set_raw |
| [[MCP4728]] | `adc_dac` | init, set_voltage, set_raw, set_all |
| [[PCF8591]] | `adc_dac` | init, read_channel, read_channel_voltage, set_dac_voltage |
| [[MCP2515]] | `comms` | init, send, recv, set_mode, set_filter, set_mask, set_one_shot, read_errors, reset |
| [[RDA5807M]] | `comms` | init, set_frequency, frequency, set_volume, mute, seek |
| [[RFM9x]] | `comms` | init, send, receive, configure, set_tx_power, last_packet_rssi, last_packet_snr, sleep |
| [[PCF8576]] | `display` | init, clear, set_digit |
| [[AHT21]] | `environmental` | init, read_temperature, read_humidity |
| [[BME280]] | `environmental` | init, temperature, pressure, humidity |
| [[BME680]] | `environmental` | init, temperature, pressure, humidity, gas_resistance |
| [[ENS160]] | `gas` | init, read_aqi, read_tvoc, read_eco2 |
| [[NEO-6]] | `gnss` | init, update, latitude, longitude, altitude |
| [[L3G4200D]] | `gyroscope` | init, angular_rate, temperature, who_am_i, data_ready, status, fifo_samples — wrapper written, `.m5b2` export pending (see note below) |
| [[L3GD20H]] | `gyroscope` | init, gyro, configure, gyro_raw, temperature, data_ready, configure_hp_filter, enable_hp_filter, configure_fifo, enable_fifo, fifo_level, read_fifo, set_power_mode |
| [[DHT11]] | `humidity` | init, read_temperature, read_humidity |
| [[MPU6050|MPU-6050]] | `imu` | init, accel_x/y/z, gyro_x/y/z, temperature, data_ready |
| [[MPU9250|MPU-9250]] | `imu` | init, accel_x/y/z, gyro_x/y/z, temperature, data_ready — wrapper written, `.m5b2` export pending |
| [[MPU9255|MPU-9255]] | `imu` | init, accel_x/y/z, gyro_x/y/z, temperature, data_ready — wrapper written, `.m5b2` export pending |
| [[MCP23017]] | `io_expander` | init, set_pin_mode, write_pin, read_pin |
| [[PCF8574]] | `io_expander` | init, set_pin_mode, write_pin, read_pin |
| [[PCF8575]] | `io_expander` | init, set_pin_mode, write_pin, read_pin |
| [[TPIC6B595]] | `io_expander` | init, write_pin, write_port, fill, off, clear, set_output_enable, write_all |
| [[APA102]] | `led` | init, fill, set_pixel, show, off, brightness, set_brightness, rotate, fill_hsv |
| [[SK6812RGBW]] | `led` | init, fill, set_pixel, show, off |
| [[WS2812B]] | `led` | init, fill, set_pixel, show, off |
| [[WS2814]] | `led` | init, fill, set_pixel, show, off |
| [[APDS9960]] | `light` | init, color_clear/red/green/blue, enable_proximity, proximity |
| [[APDS-9930]] | `light` | init, lux, proximity, ch0, ch1, configure_als, configure_proximity, disable_wait, set_als_thresholds, set_proximity_thresholds, clear_interrupt, set_proximity_offset, sleep_after_interrupt |
| [[AS5600]] | `magnetometer` | init, angle, angle_raw, is_magnet_detected/too_strong/too_weak |
| [[HMC5883L]] | `magnetometer` | init, field_x/y/z, configure, set_gain, set_mode, data_ready, status, single_measurement_x/y/z, identify_id_a/b/c, self_test_x/y/z |
| [[24AA02UID]] | `memory` | init, read_uid, read_byte, write_byte |
| [[MPR121]] | `other` | init, touched, is_touched, filtered, baseline, configure_thresholds, configure_all_thresholds, configure_sampling, configure_debounce, stop, start, reset, clear_overcurrent |
| [[ADE7953]] | `power` | init, voltage, current, current_b, active_power, active_energy, reactive_power, apparent_power, power_factor, line_frequency, line_period, waveform_sample |
| [[INA219]] | `power` | init, voltage, shunt_voltage, current, power |
| [[INA226]] | `power` | init, read_voltage, read_current, read_power |
| [[INA3221]] | `power` | init, read_voltage, read_current, read_power |
| [[BMP085]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[BMP180]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[BMP280]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[BMP384]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[BMP581]] | `pressure` | init, read_temperature, read_pressure, read_altitude — wrapper written, `.m5b2` export pending |
| [[LPS22DF]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[LPS28DFW]] | `pressure` | init, read_temperature, read_pressure, configure, set_threshold |
| [[LPS33HW]] | `pressure` | init, read_pressure, read_temperature, one_shot |
| [[MFRC522]] | `rfid` | init, is_card_present, read_uid |

**`.m5b2` export pending:** L3G4200D, MPU-9250, MPU-9255, and BMP581 have a written wrapper class but no
committed `.m5b2` yet — hand-building one requires pasting the wrapper into the real UiFlow 2 web IDE's
Block Designer and exporting the result, which hasn't been done for these four. A placeholder
`<Chip>.m5b2.note` marks the gap for L3G4200D and BMP581; see
[`python/uiflow2/UIFLOW2_BLOCKS.md`](https://github.com/tuhde/Periph/blob/main/python/uiflow2/UIFLOW2_BLOCKS.md#5-workflow-adding-a-chips-m5b2)
for the steps to close it. Every other chip listed above has both files committed.

Full source (all 52 chips) is in [`python/uiflow2/`](https://github.com/tuhde/Periph/tree/main/python/uiflow2).

## Using these blocks

Download a chip's `<Chip>.m5b2` from
[`python/uiflow2/`](https://github.com/tuhde/Periph/tree/main/python/uiflow2) (e.g.
[`environmental/aht21/AHT21.m5b2`](https://github.com/tuhde/Periph/blob/main/python/uiflow2/environmental/aht21/AHT21.m5b2))
and import it into your UiFlow 2 project via **Extension → Import**. No local tooling required, and there's
no generator to run — the committed file *is* the Designer's export.

The `periph` package must be present on the device's filesystem (or frozen into the firmware) for the
wrapper to import it at runtime.

## Adding a new chip's blocks

There's no `--check`-style CI step for `.m5b2` the way `python/uiflow1/generate.sh --check` verifies
`.m5b` — without a generator, there's nothing local to regenerate against and diff. Keeping a chip's
wrapper class and its exported `.m5b2` in sync is a manual discipline: write the wrapper, paste it into the
Block Designer, verify the generated blocks against the wrapper's methods, export, and commit both files
together. See [`UIFLOW2_BLOCKS.md` §5](https://github.com/tuhde/Periph/blob/main/python/uiflow2/UIFLOW2_BLOCKS.md#5-workflow-adding-a-chips-m5b2)
for the full step-by-step, and §6 for troubleshooting a `.m5b2` that stops behaving after a UiFlow 2 update.
