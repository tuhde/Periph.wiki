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
| [[BMA150]] | `accelerometer` | init, x, y, z |
| [[BMA180]] | `accelerometer` | init, x, y, z |
| [[LIS3DH]] | `accelerometer` | init, x, y, z, set_range, set_data_rate, set_mode, set_axes, power_down, read_raw, new_data_available, read_status, read_temperature_delta, read_adc, enable_adc, set_high_pass, reset_high_pass, set_reference, set_fifo, fifo_level, read_fifo, read_fifo_status, set_motion_interrupt, set_free_fall, set_orientation, set_latch, read_interrupt_source, set_click, read_click_source, set_activity, set_interrupt_polarity, enable_interrupt, disable_interrupt, off_interrupt, poll_interrupt, reboot, set_sdo_pullup, self_test |
| [[LSM303]] | `accelerometer` | init, accel_x, accel_y, accel_z, mag_x, mag_y, mag_z, read_acceleration, read_magnetic, read_acceleration_raw, read_magnetic_raw, set_range, set_data_rate, set_mode, set_axes, power_down, new_data_available, read_status, set_high_pass, reset_high_pass, set_reference, set_fifo, fifo_level, read_fifo, read_fifo_status, set_motion_interrupt, set_free_fall, set_orientation, set_latch, read_interrupt_source, set_click, read_click_source, set_interrupt_polarity, set_mag_range, set_mag_data_rate, set_mag_mode, mag_data_ready, read_mag_status, read_mag_identity, enable_temperature, read_temperature_delta, heading, enable_interrupt, disable_interrupt, poll_interrupt, reboot |
| [[AD7705]] | `adc_dac` | init, configure, read_raw, read_voltage, self_calibrate, system_calibrate_zero/full, get/set_offset_calibration, get/set_gain_calibration, standby, wakeup, reset |
| [[AD7706]] | `adc_dac` | init, configure, read_raw, read_voltage, self_calibrate, system_calibrate_zero/full, get/set_offset_calibration, get/set_gain_calibration, standby, wakeup, reset |
| [[HX710A]] | `adc_dac` | init, is_ready, read_raw, set_rate, read_average, tare, get_offset, set_scale, get_scale, read_weight, read_temperature_raw, power_down, power_up |
| [[HX710B]] | `adc_dac` | init, is_ready, read_raw, set_rate, read_average, tare, get_offset, set_scale, get_scale, read_weight, read_supply_diff_raw, power_down, power_up |
| [[HX711]] | `adc_dac` | init, tare, set_scale, read_weight, read_raw |
| [[HY3131]] | `adc_dac` | init, read_raw, read_voltage, data_ready, configure_ad1, set_ad1_input, set_ad1_reference, read_temperature_code, read_temperature, enable_ad2, read_ad2_raw, enable_lpf, read_lpf_raw, enable_rms, read_rms, enable_peak_hold, read_peak_min, read_peak_max, start_counter, read_flags, enable_interrupts, reset |
| [[MCP4725]] | `adc_dac` | init, set_voltage, set_raw |
| [[MCP4728]] | `adc_dac` | init, set_voltage, set_raw, set_all |
| [[PCF8591]] | `adc_dac` | init, read_channel, read_channel_voltage, set_dac_voltage |
| [[MCP2515]] | `comms` | init, send, recv, set_mode, set_filter, set_mask, set_one_shot, read_errors, reset |
| [[RDA5807M]] | `comms` | init, set_frequency, frequency, set_volume, mute, seek |
| [[RFM9x]] | `comms` | init, send, receive, configure, set_tx_power, last_packet_rssi, last_packet_snr, sleep |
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
| [[AHT21]] | `environmental` | init, read_temperature, read_humidity |
| [[BME280]] | `environmental` | init, temperature, pressure, humidity |
| [[BME680]] | `environmental` | init, temperature, pressure, humidity, gas_resistance |
| [[ENS160]] | `gas` | init, read_aqi, read_tvoc, read_eco2 |
| [[NEO-6]] | `gnss` | init, update, latitude, longitude, altitude |
| [[L3G4200D]] | `gyroscope` | init, angular_rate, temperature, who_am_i, data_ready, status, fifo_samples |
| [[L3GD20H]] | `gyroscope` | init, gyro, configure, gyro_raw, temperature, data_ready, configure_hp_filter, enable_hp_filter, configure_fifo, enable_fifo, fifo_level, read_fifo, set_power_mode |
| [[DHT11]] | `humidity` | init, read_temperature, read_humidity |
| [[MPU6050|MPU-6050]] | `imu` | init, accel_x/y/z, gyro_x/y/z, temperature, data_ready |
| [[MPU9250|MPU-9250]] | `imu` | init, accel_x/y/z, gyro_x/y/z, temperature, data_ready |
| [[MPU9255|MPU-9255]] | `imu` | init, accel_x/y/z, gyro_x/y/z, temperature, data_ready |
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
| [[23X1024]] | `memory` | init, read_byte, write_byte, fill, size, set_mode, get_mode, reset_io |
| [[24AA02UID]] | `memory` | init, read_uid, read_byte, write_byte |
| [[MX25L12845E]] | `memory` | init, size, jedec_id, read_byte, write_byte, erase_sector, deep_power_down, wake |
| [[SD-SPI]] | `memory` | init, block_count, card_type, read_byte, write_byte, fill_block, mount |
| [[DRV8830]] | `motor` | init, drive, brake, stop, set_output, output_voltage, output_direction, fault, ocp, uvlo, ots, ilimit, clear_fault, poll_interrupt |
| [[MPR121]] | `other` | init, touched, is_touched, filtered, baseline, configure_thresholds, configure_all_thresholds, configure_sampling, configure_debounce, stop, start, reset, clear_overcurrent |
| [[ADE7953]] | `power` | init, voltage, current, current_b, active_power, active_energy, reactive_power, apparent_power, power_factor, line_frequency, line_period, waveform_sample |
| [[INA219]] | `power` | init, voltage, shunt_voltage, current, power |
| [[INA226]] | `power` | init, read_voltage, read_current, read_power |
| [[INA3221]] | `power` | init, read_voltage, read_current, read_power |
| [[BMP085]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[BMP180]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[BMP280]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[BMP384]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[BMP581]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[LPS22DF]] | `pressure` | init, read_temperature, read_pressure, read_altitude |
| [[LPS28DFW]] | `pressure` | init, read_temperature, read_pressure, configure, set_threshold |
| [[LPS33HW]] | `pressure` | init, read_pressure, read_temperature, one_shot |
| [[MFRC522]] | `rfid` | init, is_card_present, read_uid |
| [[DS3231]] | `rtc` | init, set_datetime, year, month, day, weekday, hour, minute, second, read_temperature, force_temperature_conversion, set_alarm1, set_alarm2, enable_square_wave, disable_square_wave, enable_32khz_output, disable_32khz_output, oscillator_stopped, clear_oscillator_stopped, get_aging_offset, set_aging_offset, enable_interrupt, disable_interrupt, poll_interrupt |
| [[PCF8523]] | `rtc` | init, set_datetime, year, month, day, weekday, hour, minute, second, set_alarm, alarm_minute, alarm_hour, alarm_day, alarm_weekday, configure_timer_a, disable_timer_a, read_timer_a, configure_timer_b, disable_timer_b, read_timer_b, set_clock_output, disable_clock_output, offset, set_offset, configure_battery_backup, is_battery_switched_over, clear_battery_switchover, is_battery_low, oscillator_stopped, software_reset, enable_interrupt, disable_interrupt, poll_interrupt |
| [[MCP9808]] | `temperature` | init, read_temperature, set_resolution, get_resolution, shutdown, wake, is_shutdown, set_upper_limit, get_upper_limit, set_lower_limit, get_lower_limit, set_critical_limit, get_critical_limit, set_hysteresis, get_hysteresis, lock_critical_limit, lock_window_limits, is_critical_limit_locked, is_window_limits_locked, configure_alert, enable_alert, disable_alert, is_alert_asserted, clear_interrupt, poll_interrupt |
| [[TMP117]] | `temperature` | init, read_temperature, configure, get_config, is_shutdown, trigger_one_shot, is_data_ready, set_high_limit, get_high_limit, set_low_limit, get_low_limit, set_temperature_offset, get_temperature_offset, reset, unlock_eeprom, lock_eeprom, is_eeprom_busy, read_eeprom_scratch, write_eeprom_scratch, configure_alert, poll_interrupt |
| [[VL53L0X]] | `tof` | init, distance, range_valid, start_continuous, stop_continuous, read_continuous, data_ready, read_measurement, range_status, set_timing_budget, timing_budget, set_signal_rate_limit, signal_rate_limit, set_vcsel_pulse_period, vcsel_pulse_period, set_profile, set_offset, offset, set_crosstalk_compensation, recalibrate, set_address, set_interrupt_thresholds, interrupt_thresholds, model_id, revision_id, poll_interrupt, enable_interrupt, disable_interrupt |
| [[VL53L1X]] | `tof` | init, distance, range_valid, start_continuous, stop_continuous, read_continuous, data_ready, read_measurement, range_status, set_timing_budget, timing_budget, set_distance_mode, distance_mode, set_inter_measurement, inter_measurement, set_signal_rate_limit, signal_rate_limit, set_sigma_threshold, sigma_threshold, set_roi, roi, set_roi_center, roi_center, optical_center, set_offset, offset, set_crosstalk_compensation, crosstalk_compensation, calibrate_offset, calibrate_crosstalk, recalibrate, set_address, set_interrupt_thresholds, interrupt_thresholds, model_id, module_type, revision_id, poll_interrupt, enable_interrupt, disable_interrupt |

**Verification status:** only AHT21's `.m5b2` is a real Block Designer export. The `.m5b2` files for the other chips — including L3G4200D, MPU-9250, MPU-9255, BMP581 and DS3231, which were added most recently — are generated mechanically from each chip's wrapper class using the same layout as the verified template, and have not been imported into the real Block Designer. See
[`python/uiflow2/README.md`](https://github.com/tuhde/Periph/blob/main/python/uiflow2/README.md) for details.

Full source (all 70 chips) is in [`python/uiflow2/`](https://github.com/tuhde/Periph/tree/main/python/uiflow2).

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
