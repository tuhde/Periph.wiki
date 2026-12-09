# UIFlow 1

Blockly custom-block definitions that wrap Periph's MicroPython chip drivers for
[M5Stack UIFlow 1](http://block-maker.m5stack.com/) and its Block Maker. Each supported chip gets its own
folder under `python/uiflow1/<category>/<chip>/` containing a `<chip>.json` manifest, one MicroPython file
per block, and a generated `<chip>.m5b` — the importable block package — following the format used by the
UIFlow Block Maker and the community
[uiflow-custom-block-generator](https://github.com/3110/uiflow-custom-block-generator) ("3110") tool.

> **Not the same format as UIFlow 2.** M5Stack's current UIFlow 2 web IDE (uiflow2.m5stack.com) has its
> own native custom-block format, `.m5b2`, which is structurally different from `.m5b` — see [[UIFlow-2]].
> The two formats don't interoperate: a `.m5b` does not work in the UIFlow 2 app and a `.m5b2` does not
> work in UIFlow 1. Both are mandatory, non-optional deliverables for every chip.

The `.m5b` files are committed to the repo — download one and import it straight into UIFlow 1, no local
Python tooling required (see [Using these blocks](#using-these-blocks) below). They're deterministic
(byte-for-byte reproducible from their manifest and block files) and regenerated via
[`python/uiflow1/generate.sh`](https://github.com/tuhde/Periph/blob/main/python/uiflow1/generate.sh), which
CI runs in `--check` mode to catch anyone forgetting to regenerate after an edit.

> UIFlow 1 is not a fourth Python target alongside MicroPython, CircuitPython, and Linux — see [[Architecture]].
> The generated block code calls the same `periph.connection.<transport>_auto` factories as any other
> MicroPython program; on UIFlow 1 hardware these resolve to the platform's `machine` module.

## Layout

```
python/uiflow1/
  generate.sh                  # regenerates every <chip>.m5b; --check verifies they're up to date (CI runs this)
  <category>/
    <chip>/
      <chip>.json               # category, color, and block/param definitions
      <chip>_init.py            # execute block: opens the connection and constructs the driver
      <chip>_read_<value>.py    # value block(s): return one reading each
      <chip>.m5b                 # generated — importable UIFlow 1 block package
```

The manifest is named `<chip>.json`, not `blocks.json` — the generator names its output `.m5b` after the
manifest's filename, so a shared generic name would silently overwrite one chip's output with another's
if you batch-generate more than one into the same directory.

All blocks share the `Periph` category and the `#C084FC` color, matching the palette already used by the
Node-RED nodes and UIFlow 2 blocks so Periph-backed tooling looks consistent across integrations.

Each `<chip>_init` block constructs the driver via the matching `periph.connection.<transport>_auto` factory
(`i2c_auto`, `spi_auto`, `uart_auto`, `hx711_auto`, `dhtxx_auto`, or `neopixel_auto` — whichever transport the
chip uses; these all resolve to the platform's `machine` module) and stores it in a module-level global
(e.g. `_periph_aht21`) that the chip's other blocks reference. Place the init block once, before any other
block for that chip, in your flow — matching how M5Stack's own device blocks work.

Value blocks call whichever `*Full`-class getter returns a single value, so each block plugs directly into
a number/string slot elsewhere in the flow rather than returning a dict. Execute blocks (setting a DAC
voltage, writing an LED pixel, writing an expander pin, …) call the matching `*Full`-class setter with its
real arguments. Every wrapped method already exists on the underlying driver in
`python/periph/chips/<category>/<chip>.py` — the blocks add no new logic.

## Supported chips

| Chip | Category | Blocks |
|------|----------|--------|
| [[ADXL345]] | `accelerometer` | init, x, y, z |
| [[ADXL362]] | `accelerometer` | init, awake, set_range, soft_reset, temperature, x, y, z |
| [[BMA150]] | `accelerometer` | init, x, y, z |
| [[BMA180]] | `accelerometer` | init, x, y, z |
| [[LIS3DH]] | `accelerometer` | init, disable_interrupt, enable_adc, enable_interrupt, fifo_level, new_data_available, off_interrupt, poll_interrupt, power_down, read_adc, read_click_source, read_fifo, read_fifo_status, read_interrupt_source, read_raw, read_status, read_temperature_delta, reboot, reset_high_pass, self_test, set_activity, set_axes, set_click, set_data_rate, set_fifo, set_free_fall, set_high_pass, set_interrupt_polarity, set_latch, set_mode, set_motion_interrupt, set_orientation, set_range, set_reference, set_sdo_pullup, x, y, z |
| [[LSM303]] | `accelerometer` | init, accel_x, accel_y, accel_z, disable_interrupt, enable_interrupt, enable_temperature, fifo_level, heading, mag_data_ready, mag_x, mag_y, mag_z, new_data, poll_interrupt, power_down, read_acceleration, read_click_source, read_fifo, read_interrupt_source, read_magnetic, reboot, reset_high_pass, set_axes, set_click, set_data_rate, set_fifo, set_free_fall, set_high_pass, set_interrupt_polarity, set_latch, set_mag_data_rate, set_mag_mode, set_mag_range, set_mode, set_motion_interrupt, set_orientation, set_range, set_reference, status, temperature |
| [[AD7705]] | `adc_dac` | init, configure, get/set_gain_calibration, get/set_offset_calibration, read_raw, read_voltage, reset, self_calibrate, standby, system_calibrate_full, system_calibrate_zero, wakeup |
| [[AD7706]] | `adc_dac` | init, configure, get/set_gain_calibration, get/set_offset_calibration, read_raw, read_voltage, reset, self_calibrate, standby, system_calibrate_full, system_calibrate_zero, wakeup |
| [[HX710A]] | `adc_dac` | init, get_offset, get_scale, is_ready, power_down, power_up, read_average, read_raw, read_temperature_raw, read_weight, set_rate, set_scale, tare |
| [[HX710B]] | `adc_dac` | init, get_offset, get_scale, is_ready, power_down, power_up, read_average, read_raw, read_supply_diff_raw, read_weight, set_rate, set_scale, tare |
| [[HX711]] | `adc_dac` | init, read_raw, read_weight, set_scale, tare |
| [[HY3131]] | `adc_dac` | init, read_raw, read_voltage, data_ready, configure_ad1, set_ad1_input, set_ad1_reference, read_temperature_code, read_temperature, enable_ad2, read_ad2_raw, enable_lpf, read_lpf_raw, enable_rms, read_rms, enable_peak_hold, read_peak_min, read_peak_max, start_counter, read_flags, enable_interrupts, reset |
| [[MCP4725]] | `adc_dac` | init, set_raw, set_voltage |
| [[MCP4728]] | `adc_dac` | init, set_all, set_raw, set_voltage |
| [[PCF8591]] | `adc_dac` | init, read_channel, read_channel_voltage, set_dac_voltage |
| [[MCP2515]] | `comms` | init, read_errors, recv, reset, send, set_filter, set_mask, set_mode, set_one_shot |
| [[RDA5807M]] | `comms` | init, frequency, mute, seek, set_frequency, set_volume |
| [[RFM9x]] | `comms` | init, configure, last_packet_rssi, last_packet_snr, receive, send, set_tx_power, sleep |
| [[IL0373]] | `display` | init, clear, set_pixel, draw_line, draw_rect, show, sleep |
| [[IL0376F]] | `display` | init, clear, set_pixel, draw_line, draw_rect, set_mode, show, sleep |
| [[IL0398]] | `display` | init, clear, set_pixel, draw_line, draw_rect, show, sleep |
| [[IL3820]] | `display` | init, clear, set_pixel, get_pixel, draw_line, draw_rect, show, show_region, refresh, set_temperature, set_flip, sleep, wake |
| [[IL91874]] | `display` | init, clear, set_pixel, draw_line, draw_rect, show, sleep |
| [[PCF8576]] | `display` | init, clear, set_digit |
| [[SSD1331]] | `display` | init, clear, set_pixel, draw_line, draw_rect, show, display |
| [[SSD1677]] | `display` | init, clear, set_pixel, get_pixel, draw_line, draw_rect, show, show_region, refresh, set_update_mode, set_flip, sleep, wake |
| [[SSD1675A]] | `display` | init, clear, set_pixel, get_pixel, draw_line, draw_rect, show, show_region, refresh, set_temperature, set_flip, sleep, wake |
| [[SSD1680]] | `display` | init, clear, set_pixel, get_pixel, draw_line, draw_rect, show, show_region, refresh, set_update_mode, set_flip, sleep, wake |
| [[SSD1681]] | `display` | init, clear, set_pixel, get_pixel, draw_line, draw_rect, show, show_region, refresh, set_update_mode, set_flip, sleep, wake |
| [[ST7036]] | `display` | init, clear, home, set_cursor, write, print_at, set_contrast, cursor, display |
| [[UC1611s]] | `display` | init, clear, fill, set_pixel, draw_line, draw_rect, show, show_page, set_contrast, set_display, set_invert, set_flip, set_scroll_line, sleep, wake |
| [[UC8159]] | `display` | init, clear, set_pixel, draw_line, draw_rect, show, sleep |
| [[UC8176]] | `display` | init, clear, set_pixel, draw_line, draw_rect, show, sleep |
| [[UC8179]] | `display` | init, clear, set_pixel, draw_line, draw_rect, show, sleep |
| [[UC8276C]] | `display` | init, clear, set_pixel, draw_line, draw_rect, show, sleep |
| [[AHT21]] | `environmental` | init, read_humidity, read_temperature |
| [[BME280]] | `environmental` | init, humidity, pressure, temperature |
| [[BME680]] | `environmental` | init, gas_resistance, humidity, pressure, temperature |
| [[ENS160]] | `gas` | init, read_aqi, read_eco2, read_tvoc |
| [[NEO-6]] | `gnss` | init, altitude, latitude, longitude, update |
| [[L3G4200D]] | `gyroscope` | init, data_ready, fifo_samples, read_angular_rate, read_temperature, status, who_am_i |
| [[L3GD20H]] | `gyroscope` | init, configure, configure_fifo, configure_hp_filter, data_ready, enable_fifo, enable_hp_filter, fifo_level, gyro, gyro_raw, read_fifo, set_power_mode, temperature |
| [[DHT11]] | `humidity` | init, read_humidity, read_temperature |
| [[MPU6050|MPU-6050]] | `imu` | init, accel_x/y/z, data_ready, gyro_x/y/z, temperature |
| [[MPU9250|MPU-9250]] | `imu` | init, accel_x/y/z, data_ready, gyro_x/y/z, temperature |
| [[MPU9255|MPU-9255]] | `imu` | init, accel_x/y/z, data_ready, gyro_x/y/z, temperature |
| [[MCP23017]] | `io_expander` | init, read_pin, set_pin_mode, write_pin |
| [[PCF8574]] | `io_expander` | init, read_pin, set_pin_mode, write_pin |
| [[PCF8575]] | `io_expander` | init, read_pin, set_pin_mode, write_pin |
| [[TPIC6B595]] | `io_expander` | init, clear, fill, off, set_output_enable, write_all, write_pin, write_port |
| [[APA102]] | `led` | init, brightness, fill, fill_hsv, off, rotate, set_brightness, set_pixel, show |
| [[SK6812RGBW]] | `led` | init, fill, off, set_pixel, show |
| [[WS2812B]] | `led` | init, fill, off, set_pixel, show |
| [[WS2814]] | `led` | init, fill, off, set_pixel, show |
| [[APDS9960]] | `light` | init, color_blue/clear/green/red, enable_proximity, proximity |
| [[APDS-9930]] | `light` | init, ch0, ch1, clear_interrupt, configure_als, configure_proximity, disable_wait, lux, proximity, set_als_thresholds, set_proximity_offset, set_proximity_thresholds, sleep_after_interrupt |
| [[AS5600]] | `magnetometer` | init, angle, angle_raw, is_magnet_detected/too_strong/too_weak |
| [[HMC5883L]] | `magnetometer` | init, configure, data_ready, field_x/y/z, identify_id_a/b/c, self_test_x/y/z, set_gain, set_mode, single_measurement_x/y/z, status |
| [[23X1024]] | `memory` | init, read_byte, write_byte, fill, size, set_mode, get_mode, reset_io |
| [[24AA02UID]] | `memory` | init, read_byte, read_uid, write_byte |
| [[MX25L12845E]] | `memory` | init, size, jedec_id, read_byte, write_byte, erase_sector, deep_power_down, wake |
| [[SD-SPI]] | `memory` | init, block_count, card_type, read_byte, write_byte, fill_block, mount |
| [[DRV8830]] | `motor` | init, drive, brake, stop, set_output, output_voltage, output_direction, fault, ocp, uvlo, ots, ilimit, clear_fault, poll_interrupt |
| [[MPR121]] | `other` | init, baseline, clear_overcurrent, configure_all_thresholds, configure_debounce, configure_sampling, configure_thresholds, filtered, is_touched, reset, start, stop, touched |
| [[ADE7953]] | `power` | init, active_energy, active_power, apparent_power, current, current_b, line_frequency, line_period, power_factor, reactive_power, voltage, waveform_sample |
| [[INA219]] | `power` | init, current, power, shunt_voltage, voltage |
| [[INA226]] | `power` | init, read_current, read_power, read_voltage |
| [[INA3221]] | `power` | init, read_current, read_power, read_voltage (each takes a channel param) |
| [[BMP085]] | `pressure` | init, read_altitude, read_pressure, read_temperature |
| [[BMP180]] | `pressure` | init, read_altitude, read_pressure, read_temperature |
| [[BMP280]] | `pressure` | init, read_altitude, read_pressure, read_temperature |
| [[BMP384]] | `pressure` | init, read_altitude, read_pressure, read_temperature |
| [[BMP581]] | `pressure` | init, read_altitude, read_pressure, read_temperature |
| [[LPS22DF]] | `pressure` | init, read_altitude, read_pressure, read_temperature |
| [[LPS28DFW]] | `pressure` | init, configure, read_pressure, read_temperature, set_threshold |
| [[LPS33HW]] | `pressure` | init, one_shot, read_pressure, read_temperature |
| [[MFRC522]] | `rfid` | init, is_card_present, read_uid |
| [[DS3231]] | `rtc` | init, set_datetime, year, month, day, weekday, hour, minute, second, read_temperature, force_temperature_conversion, set_alarm1, set_alarm2, enable_square_wave, disable_square_wave, enable_32khz_output, disable_32khz_output, oscillator_stopped, clear_oscillator_stopped, get_aging_offset, set_aging_offset, enable_interrupt, disable_interrupt, poll_interrupt |
| [[PCF8523]] | `rtc` | init, set_datetime, year, month, day, weekday, hour, minute, second, set_alarm, alarm_minute, alarm_hour, alarm_day, alarm_weekday, configure_timer_a, disable_timer_a, read_timer_a, configure_timer_b, disable_timer_b, read_timer_b, set_clock_output, disable_clock_output, offset, set_offset, configure_battery_backup, is_battery_switched_over, clear_battery_switchover, is_battery_low, oscillator_stopped, software_reset, enable_interrupt, disable_interrupt, poll_interrupt |
| [[MCP9808]] | `temperature` | init, read_temperature, set_resolution, get_resolution, shutdown, wake, is_shutdown, set_upper_limit, get_upper_limit, set_lower_limit, get_lower_limit, set_critical_limit, get_critical_limit, set_hysteresis, get_hysteresis, lock_critical_limit, lock_window_limits, is_critical_limit_locked, is_window_limits_locked, configure_alert, enable_alert, disable_alert, is_alert_asserted, clear_interrupt, poll_interrupt |
| [[TMP117]] | `temperature` | init, read_temperature, configure, get_config, is_shutdown, trigger_one_shot, is_data_ready, set_high_limit, get_high_limit, set_low_limit, get_low_limit, set_temperature_offset, get_temperature_offset, reset, unlock_eeprom, lock_eeprom, is_eeprom_busy, read_eeprom_scratch, write_eeprom_scratch, configure_alert, poll_interrupt |
| [[VL53L0X]] | `tof` | init, distance, range_valid, start_continuous, stop_continuous, read_continuous, data_ready, read_measurement, range_status, set_timing_budget, timing_budget, set_signal_rate_limit, signal_rate_limit, set_vcsel_pulse_period, vcsel_pulse_period, set_profile, set_offset, offset, set_crosstalk_compensation, recalibrate, set_address, set_interrupt_thresholds, interrupt_thresholds, model_id, revision_id, poll_interrupt, enable_interrupt, disable_interrupt |
| [[VL53L1X]] | `tof` | init, distance, range_valid, start_continuous, stop_continuous, read_continuous, data_ready, read_measurement, range_status, set_timing_budget, timing_budget, set_distance_mode, distance_mode, set_inter_measurement, inter_measurement, set_signal_rate_limit, signal_rate_limit, set_sigma_threshold, sigma_threshold, set_roi, roi, set_roi_center, roi_center, optical_center, set_offset, offset, set_crosstalk_compensation, crosstalk_compensation, calibrate_offset, calibrate_crosstalk, recalibrate, set_address, set_interrupt_thresholds, interrupt_thresholds, model_id, module_type, revision_id, poll_interrupt, enable_interrupt, disable_interrupt |

Full source (all 70 chips) is in [`python/uiflow1/`](https://github.com/tuhde/Periph/tree/main/python/uiflow1).

## Using these blocks

**Option A — import the committed `.m5b`.** Download a chip's `<chip>.m5b` from
[`python/uiflow1/`](https://github.com/tuhde/Periph/tree/main/python/uiflow1) (e.g.
[`environmental/aht21/aht21.m5b`](https://github.com/tuhde/Periph/blob/main/python/uiflow1/environmental/aht21/aht21.m5b))
and import it into your UIFlow 1 project via **Extension → Import**. No local tooling required.

**Option B — UIFlow Block Maker.** Open [block-maker.m5stack.com](http://block-maker.m5stack.com/), create
a block using the same `category`/`color`/`params` as the chip's `<chip>.json`, and paste in the matching
`.py` file's contents for each block's code field.

**Option C — uiflow-custom-block-generator.** Install the generator and point it at a chip's `<chip>.json`
to reproduce the committed `.m5b` yourself:

```sh
pip install git+https://github.com/3110/uiflow-custom-block-generator
python -m uiflow_custom_block_generator python/uiflow1/environmental/aht21/aht21.json
```

Then import the generated `.m5b` into your UIFlow 1 project via **Extension → Import**.

Either way, the `periph` package must be present on the device's filesystem (or frozen into the firmware)
for the blocks to import it at runtime.

## Keeping `.m5b` files in sync

`.m5b` output is deterministic — regenerating from an unchanged manifest and block files always produces
the same bytes. Whenever you add a chip or edit an existing `<chip>.json` / block `.py` file, regenerate
before committing:

```sh
python/uiflow1/generate.sh          # regenerates every <chip>.m5b in place
python/uiflow1/generate.sh --check  # exits 1 if any .m5b is missing or stale (used in CI)
```
