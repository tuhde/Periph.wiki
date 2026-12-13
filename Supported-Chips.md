# Supported Chips

| Chip | Category | Transports | Description |
|------|----------|------------|-------------|
| [[23X1024]] | `memory` | SPI | 23LC1024/23A1024 1-Mbit (128 KiB) serial SRAM: zero write time, unlimited cycles, byte/page/sequential modes |
| [[24AA02UID]] | `memory` | I²C | 2 Kbit (256-byte) EEPROM with factory-programmed 32-bit unique serial number, fixed 0x50 |
| [[47XXX]] | `memory` | I²C | EERAM 47L04/47C04/47L16/47C16: 512/2048-byte SRAM with automatic EEPROM Store/Recall, Auto-Store, block protect, software Store/Recall via control registers (0x18+) and SRAM at 0x50+ |
| [[AD5243]] | `adc_dac` | I²C | Dual 256-position I²C digital potentiometer (3-terminal), RAB 2.5/10/50/100 kΩ, volatile wiper with midscale preset, per-channel shutdown, fixed address 0x2C |
| [[AD5248]] | `adc_dac` | I²C | Dual 256-position I²C digital rheostat (2-terminal), RAB 2.5/10/50/100 kΩ, volatile wiper with midscale preset, per-channel shutdown, four addresses 0x2C–0x2F via AD0/AD1 |
| [[AD5251]] | `adc_dac` | I²C | Analog Devices AD5251: dual 6-bit I²C digital potentiometer (50 kΩ), nonvolatile wiper storage, 12 user EEMEM bytes, quick increment/decrement and ±6 dB commands, stored RAB tolerance, WP pin, I²C 0x2C–0x2F |
| [[AD5252]] | `adc_dac` | I²C | Analog Devices AD5252: dual 8-bit I²C digital potentiometer (1 kΩ, 10 kΩ, 50 kΩ or 100 kΩ), nonvolatile wiper storage, 12 user EEMEM bytes, quick increment/decrement and ±6 dB commands, stored RAB tolerance, WP pin, I²C 0x2C–0x2F |
| [[AD7705]] | `adc_dac` | SPI | 2-channel, 16-bit sigma-delta ADC, programmable gain 1–128, self-/system-calibration, fully external reference |
| [[AD7706]] | `adc_dac` | SPI | 3-channel pseudo-differential (shared COMMON), 16-bit sigma-delta ADC, programmable gain 1–128, self-/system-calibration, fully external reference |
| [[ADE7953]] | `power` | SPI, I²C, UART | Single-phase multifunction metering IC: active/reactive/apparent energy, RMS voltage/current, power factor, neutral-current tamper detection, autodetected transport |
| [[ADS1013]] | `adc_dac` | I²C | 1-channel 12-bit ΔΣ ADC with fixed ±2.048 V range, 128–3300 SPS, internal reference; no PGA, mux or comparator. |
| [[ADS1014]] | `adc_dac` | I²C | 1-channel 12-bit ΔΣ ADC with PGA (±6.144–±0.256 V), 128–3300 SPS, internal reference, programmable comparator and ALERT/RDY pin. |
| [[ADS1015]] | `adc_dac` | I²C | 4-channel 12-bit ΔΣ ADC with input mux, PGA (±6.144–±0.256 V), 128–3300 SPS, internal reference, programmable comparator and ALERT/RDY pin. |
| [[ADS1113]] | `adc_dac` | I²C | 1-channel 16-bit ΔΣ ADC with fixed ±2.048 V range, 8–860 SPS, internal reference; no PGA, mux or comparator |
| [[ADS1114]] | `adc_dac` | I²C | 1-channel 16-bit ΔΣ ADC with PGA (±6.144–±0.256 V), 8–860 SPS, internal reference, programmable comparator and ALERT/RDY pin |
| [[ADS1115]] | `adc_dac` | I²C | 4-channel 16-bit ΔΣ ADC with input mux, PGA (±6.144–±0.256 V), 8–860 SPS, internal reference, programmable comparator and ALERT/RDY pin |
| [[ADS7828]] | `adc_dac` | I²C | 8-channel 12-bit SAR ADC (single-ended or differential), internal 2.5 V reference, 50 kSPS, command-byte interface, four addresses |
| [[ADXL345]] | `accelerometer` | I²C, SPI | 3-axis MEMS accelerometer, ±2–±16 g, 13-bit, 32-level FIFO, tap/activity/free-fall detection |
| [[ADXL362]] | `accelerometer` | SPI | Ultralow-power 3-axis MEMS accelerometer, ±2–±8 g, 12-bit, 512-sample FIFO, 270 nA autonomous wake-up mode |
| [[AHT10]] | `environmental` | I²C | Calibrated temperature + humidity, 1.8–3.6 V, fixed 0x38, command-based protocol, no CRC |
| [[AHT20]] | `environmental` | I²C | Calibrated temperature + humidity, 2.2–5.5 V, fixed 0x38, command-based protocol, optional CRC |
| [[AHT21]] | `environmental` | I²C | Calibrated temperature + humidity, fixed 0x38, command-based protocol |
| [[AK8975]] | `magnetometer` | I²C | AKM AK8975 3-axis Hall-sensor compass: single measurement (≤ 9 ms), ±1229 µT / 0.3 µT/LSB, fuse-ROM sensitivity adjustment, self-test, DRDY, I²C 0x0C–0x0F |
| [[AM2315]] | `environmental` | I²C | Cabled temperature + humidity probe, same Modbus-style I²C protocol as the AM2320 (CRC-16, wake-up required, ≥ 2 s between reads), 3.5–5.5 V, fixed address 0x5C |
| [[AM2320]] | `environmental` | I²C | Temperature + humidity, 3.1–5.5 V, fixed 0x5C, Modbus-style frames with CRC-16, sleeps between reads (wake-up required) |
| [[APA102]] | `led` | SPI | Addressable RGB LED, 32-bit per pixel, 5-bit hardware brightness, BGR wire order, 2-wire synchronous SPI |
| [[APDS-9250]] | `light` | I²C | Broadcom APDS-9250 digital RGB/IR/ALS sensor: 20-bit channels, five gains, 3.125–400 ms integration, threshold/variation interrupt, address 0x52 |
| [[APDS-9930]] | `light` | I²C | Digital ambient light (dual-channel, IR-compensated) and proximity sensor, factory-calibrated to 100 mm, fixed 0x39 |
| [[APDS9960]] | `light` | I²C | Digital proximity, 16-bit RGBC ambient light, and 4-directional gesture sensor, fixed 0x39 |
| [[AS5600]] | `magnetometer` | I²C | 12-bit contactless magnetic rotary position sensor, 0.088°/LSB, fixed 0x36 |
| [[AS7262]] | `color` | I²C | ams OSRAM AS7262 6-channel visible spectral-ID sensor (450/500/550/570/600/650 nm, 40 nm FWHM): 16-bit raw and calibrated float outputs, gain 1–64×, integration time, one-shot/continuous, LED drivers, virtual-register I²C interface, fixed address 0x49 |
| [[AT24C02N]] | `memory` | I²C | Serial EEPROM 256 × 8: 8-byte page write, ACK polling, 5 ms write cycle, WP pin, I²C 0x50–0x57 |
| [[AT24C64]] | `memory` | I²C | Serial EEPROM 8192 × 8: 32-byte page write, ACK polling, 10 ms write cycle (20 ms at 1.8 V), WP on upper quadrant, I²C 0x50–0x57 |
| [[AXP2101]] | `power` | I²C | Single-cell Li-ion PMIC: 1.5 A switch charger, 4 DCDC + 9 LDO outputs, 14-bit ADC, E-Gauge fuel gauge, power key, watchdog, JEITA, 24-source interrupts |
| [[BH1750FVI]] | `light` | I²C | ROHM BH1750FVI digital ambient light sensor: 16-bit lux output (raw / 1.2), continuous or one-time H (1 lx), H2 (0.5 lx) and L (4 lx) modes, adjustable measurement-time register (31–254), addresses 0x23 / 0x5C, no registers |
| [[BMA150]] | `accelerometer` | I²C | Triaxial 10-bit MEMS accelerometer, ±2–±8 g, temperature output, low-g/high-g/any-motion interrupts |
| [[BMA180]] | `accelerometer` | I²C | Triaxial 14-bit MEMS accelerometer, ±1–±16 g, selectable bandwidth, low-g/high-g/slope/tap interrupts, offset calibration |
| [[BME280]] | `environmental` | I²C, SPI | Combined humidity + pressure + temperature; BMP280 + humidity front-end; ±3 %RH, ±1 hPa, ±1 °C; forced and normal modes; IIR filter |
| [[BME680]] | `environmental` | I²C | 4-in-1 environmental sensor: temperature, pressure, humidity, and MOx gas resistance; 10-slot heater profile; outputs raw Ω |
| [[BME688]] | `environmental` | I²C | Bosch 4-in-1 environmental sensor with MOX gas sensor: forced and parallel heater profiles (10 steps), IIR filter, compensated T/P/RH and gas resistance, addresses 0x76/0x77, variant ID 0x01 |
| [[BMP085]] | `pressure` | I²C | Piezo-resistive barometric pressure + temperature, 300–1100 hPa, four oversampling modes, fixed 0x77; BMP180 is the function-compatible successor |
| [[BMP180]] | `pressure` | I²C | Barometric pressure + temperature, 300–1100 hPa |
| [[BMP280]] | `pressure` | I²C, SPI | Barometric pressure + temperature, 300–1100 hPa, configurable oversampling ×1–×16, IIR filter |
| [[BMP384]] | `pressure` | I²C, SPI | High-precision barometric pressure + temperature, 300–1250 hPa, configurable oversampling ×1–×32, IIR filter, FIFO |
| [[BMP581]] | `pressure` | I²C, SPI | Barometric pressure + temperature, 30–125 kPa, 24-bit, IIR filter, FIFO |
| [[BNO055]] | `imu` | I²C | Bosch BNO055 9-axis IMU with on-chip sensor fusion: Euler angles, quaternion, linear acceleration, gravity, calibration status/offsets, 13 operation modes, I²C 0x28/0x29 |
| [[BQ32000]] | `rtc` | I²C | I²C real-time clock/calendar with automatic VBACK switchover, trickle charger, oscillator-fail flag, ±ppm calibration and IRQ test output, fixed address 0x68 |
| [[BU9796]] | `display` | I²C | Low duty LCD segment driver (BU97960MUV datasheet): 1/8 duty up to 120 segments or 1/4 duty, 32-step EVR contrast, frame inversion, fixed address 0x3E |
| [[CAT24C512]] | `memory` | I²C | Serial EEPROM 65536 × 8: 128-byte page write, ECC, ACK polling, 5 ms write cycle, 1 MHz, WP pin, I²C 0x50–0x57 |
| [[CAT5171]] | `adc_dac` | I²C | Single 256-position I²C digital potentiometer (3-terminal), RAB 50/100 kΩ, volatile wiper with midscale preset, shutdown, two addresses (0x2C/0x2D) |
| [[CCS811]] | `gas` | I²C | ScioSense CCS811 MOx gas sensor: eCO₂ and TVOC, drive modes 1–4, nINT, baseline/environment registers, bootloader + application mode, address 0x5A/0x5B |
| [[CS43L22]] | `adc_dac` | I²C | Low-power stereo audio DAC with headphone and Class-D speaker amplifiers, DSP (tone, limiter, beep), analog passthrough; I²C control port, I²S audio, ID-register probe |
| [[DHT11]] | `humidity` | DHTxx | Low-cost temperature + humidity, single-wire protocol, ±2 °C / ±5 %RH, 2 s min sampling interval |
| [[DRV2605]] | `motor` | I²C | Haptic driver for ERM/LRA actuators: 123-effect ROM library, waveform sequencer, RTP, smart-loop auto-calibration |
| [[DRV8830]] | `motor` | I²C | Brushed DC H-bridge with PWM output-voltage regulation, current limit, fault reporting, 9 selectable addresses |
| [[DS1307]] | `rtc` | I²C | Maxim DS1307 BCD real-time clock: 56-byte battery-backed RAM, square-wave output, 100 kHz I²C, fixed 0x68 |
| [[DS1371]] | `rtc` | I²C | Maxim DS1371 32-bit binary counter clock: 24-bit alarm/watchdog counter, SQW/INT output, WDS strobe input, fixed 0x68 |
| [[DS1881]] | `adc_dac` | I²C | Dual nonvolatile audio log-taper digital potentiometer: 1 dB steps 0 to −62 dB + mute (or DS1808-compatible 33 positions), zero-crossing detection, EEPROM storage, eight addresses |
| [[DS3502]] | `adc_dac` | I²C | 7-bit (128-position) nonvolatile digital potentiometer, 10 kΩ, wiper bias up to 15.5 V, SRAM wiper + EEPROM power-up value, four addresses 0x28–0x2B |
| [[DS3231]] | `rtc` | I²C | Extremely accurate RTC with integrated TCXO/crystal, ±2 ppm (±3.5 ppm industrial), 2 alarms, digital temp sensor, fixed 0x68 |
| [[ENS160]] | `gas` | I²C, SPI | Digital multi-gas sensor: TVOC, eCO2, AQI-UBA (1–5), automatic baseline correction |
| [[ES8311]] | `adc_dac` | I²C | Low-power mono audio codec: ADC with PGA / ALC / EQ, DAC with DRC / EQ, differential output, PDM mic input, I²S port (control port only) |
| [[FXAS21002C]] | `gyroscope` | I²C, SPI | 3-axis gyroscope: ±250/500/1000/2000 dps (doubled to ±4000), ODR 12.5–800 Hz, LPF/HPF, 32-sample FIFO, rate-threshold interrupt, temperature, I²C 0x20/0x21 and SPI |
| [[FXOS8700]] | `accelerometer` | I²C | 14-bit accelerometer + 16-bit magnetometer e-compass, hybrid-mode 12-byte burst, 32-sample FIFO, freefall/motion, tap, orientation, mag auto-calibration |
| [[GC9A01]] | `display` | SPI | 240×240 colour TFT LCD controller/driver (round 1.28" modules): frame memory on chip, no framebuffer needed, RGB565, rotation, hardware scroll; shares the MIPI DCS base with other colour TFT controllers |
| [[HD44780]] | `display` | I²C, GPIO 4-bit | Character LCD controller/driver (8×1 to 40×2 / 20×4) via PCF8574 backpack, 4-bit parallel or native I²C (AiP31068, RW1063); A00 / A02 character ROM, 8 custom characters; compatible: SPLC780D |
| [[HDC1008]] | `humidity` | I²C | Low-power digital humidity and temperature sensor, 14/11/8-bit results, integrated heater, battery-low flag, data-ready pin, addresses 0x40–0x43 |
| [[HDC1080]] | `humidity` | I²C | Low-power digital humidity and temperature sensor, 14/11/8-bit results, integrated heater, battery-low flag, manufacturer/device ID registers, fixed address 0x40 |
| [[HMC5883L]] | `magnetometer` | I²C | 3-axis AMR magnetometer, 12-bit ADC, ±0.88–±8.1 Ga in 8 gain ranges, averaging 1–8, up to 75 Hz continuous, fixed address 0x1E |
| [[HS30xx]] | `humidity` | I²C | Renesas HS3xxx (HS3001/3002/3003) relative humidity and temperature sensor, 8–14-bit programmable resolution, fixed address 0x44, no ID probe |
| [[HS40xx]] | `humidity` | I²C | Renesas HS40xx (HS4001/HS4003; HS4002 and HS401x are physical variants without a separate alias) humidity and temperature sensor: hold/no-hold measurements, periodic mode, programmable alert thresholds, CRC-8, sensor ID, fixed address 0x54 |
| [[HT16K33]] | `led` | I²C | RAM-mapping 16×8 LED controller driver with 13×3 key scan, 16-step dimming, blink, interrupt output, addresses 0x70–0x77 (28-pin) |
| [[HTS221]] | `humidity` | I²C | ST HTS221 capacitive relative humidity (±3.5 %rH) and temperature (±0.5 °C) sensor: 16-bit outputs with per-device linear calibration, one-shot or 1/7/12.5 Hz, averaging, heater, DRDY pin, fixed address 0x5F, WHO_AM_I 0xBC |
| [[HTU21D-F]] | `humidity` | I²C | Humidity and temperature, 12/14-bit default (8/12, 10/13, 11/11 selectable), on-chip heater, CRC-8, hold/no-hold master, I²C 0x40 |
| [[HTU31D]] | `humidity` | I²C | TE Connectivity HTU31D digital humidity (±2 %RH) and temperature (±0.2 °C) sensor: command-driven with OSR 0–3, CRC-8, heater, diagnostic byte, serial number, 3.0–5.5 V, addresses 0x40/0x41 (IC_Add) |
| [[HUB75-Panel]] | `led` | HUB75 | HUB75 / HUB75E RGB LED matrix panels, single or chained grids, binary code modulation, ordered dithering, per-colour and per-panel correction |
| [[HX710A]] | `adc_dac` | GPIO bit-bang | 24-bit ADC for load cells with built-in temperature sensor, fixed gain 128, HX711 2-wire protocol |
| [[HX710B]] | `adc_dac` | GPIO bit-bang | 24-bit ADC for load cells with DVDD−AVDD battery-voltage-difference detection, fixed gain 128, HX711 2-wire protocol |
| [[HX711]] | `adc_dac` | GPIO bit-bang | 24-bit ADC for load cells, gain 128/64/32, custom 2-wire protocol |
| [[HY3131]] | `adc_dac` | SPI | 24-bit DMM analog front end: 24-bit AD1, 19-bit AD2/AD3, LPF, true-RMS, peak hold, frequency counter, 1.2 V reference, temperature sensor |
| [[ICM-20948]] | `imu` | I²C | 9-axis IMU: 3-axis gyro (±250–±2000 dps), 3-axis accel (±2–±16 g), AK09916 magnetometer, 4 KiB FIFO, four register banks, wake-on-motion |
| [[IL0373]] | `display` | SPI | 104×212 black/white e-paper controller (Waveshare 2.13inch e-Paper (D)): DisplayConnection (SPI + D/C#, RES#, BUSY), vendor power flow, half-duplex reads (status, temperature, revision, VCOM, OTP) |
| [[IL0376F]] | `display` | SPI | up to 200×300 black/white/red e-paper controller with 2-bit gray (Waveshare 1.54inch e-Paper (B/C) V1, unverified; legacy, lowest priority): DisplayConnection (SPI + D/C, RES#, BUSY_N), no OTP — eight host-written LUTs required, half-duplex reads (implemented in all languages, not yet tested on hardware) |
| [[IL0398]] | `display` | SPI | 400×300 black/white e-paper controller, also written IL0389 (Waveshare 4.2inch e-Paper V1, unverified): DisplayConnection (SPI + D/C#, RES#, BUSY_N), UC8276C-family command set without `AUTO`, half-duplex reads |
| [[IL3820]] | `display` | SPI | up to 240×320 black/white e-paper controller (Waveshare 2.9inch e-Paper V1, unverified; legacy): DisplayConnection (SPI + D/C#, RES#, BUSY active high, write-only, ≤ 4 MHz), single RAM plane, 30-byte user LUT, host-supplied temperature (implemented in all languages, not yet tested on hardware) |
| [[IL91874]] | `display` | SPI | up to 320×300 black/white(/red) e-paper controller (Waveshare 2.7inch e-Paper V1 and (B) V1, unverified; legacy): DisplayConnection (SPI + D/C, RES#, BUSY_N), UC8151-family command set with partial-window update, half-duplex reads |
| [[ILI9341]] | `display` | SPI | 240×320 colour TFT LCD controller/driver (2.2"–3.2" modules): frame memory on chip, no framebuffer needed, RGB565, rotation, hardware scroll; shares the MIPI DCS base with other colour TFT controllers |
| [[ILI9488]] | `display` | SPI | 320×480 colour TFT LCD controller/driver (3.5" modules): frame memory on chip, no framebuffer needed, 18-bit colour over SPI (RGB565 API), rotation, hardware scroll; shares the MIPI DCS base with other colour TFT controllers |
| [[INA219]] | `power` | I²C, SMBus | 26V 12-bit current/voltage/power monitor |
| [[INA226]] | `power` | I²C, SMBus | 36V 16-bit current/voltage/power monitor with hardware averaging |
| [[INA260]] | `power` | I²C, SMBus | 36V 16-bit current/voltage/power monitor with integrated 2 mΩ shunt (±15 A), no calibration |
| [[INA3221]] | `power` | I²C, SMBus | 26V 3-channel current/voltage monitor |
| [[IS31FL3731]] | `led` | I²C | ISSI/Lumissil IS31FL3731 9×16 CharliePlex LED matrix driver: per-LED 8-bit PWM, blink, 8 frames with auto-play and breathing, audio modulation, paged registers (0xFD), INTB, addresses 0x74–0x77 |
| [[ISL29125]] | `color` | I²C | Renesas ISL29125 RGB colour light sensor: 16/12-bit ADC, 375/10000 lux ranges, IR compensation, threshold interrupt, address 0x44 |
| [[IST8310]] | `magnetometer` | I²C | iSentek IST8310 3-axis AMR magnetometer: ±1600/±2500 µT, 0.3 µT/LSB, single measurement with DRDY, averaging, heading helper, soft reset; register map unverified (not in public datasheet), I²C 0x0C–0x0F |
| [[ITG3200]] | `gyroscope` | I²C | InvenSense ITG-3200 3-axis gyroscope: ±2000 °/s (14.375 LSB/(°/s)), DLPF 256–5 Hz, sample rate up to 8 kHz, die temperature, clock source select, axis standby, data-ready interrupt, I²C 0x68/0x69 |
| [[L3G4200D]] | `gyroscope` | I²C, SPI | 3-axis MEMS gyroscope, ±250/±500/±2000 dps, 100–800 Hz ODR, 32-slot FIFO per axis, 8-bit temperature sensor, low-/high-pass filters |
| [[L3GD20H]] | `gyroscope` | I²C, SPI | 3-axis MEMS gyroscope, ±250/±500/±2000 dps, 16-bit, 32-slot FIFO, 95–760 Hz ODR; also supports L3GD20 (WHO_AM_I 0xD4) |
| [[LC709203F]] | `power` | I²C | 1-cell Li-ion fuel gauge (RSOC, voltage, temperature) without sense resistor, CRC-8 protocol, ALARMB output, fixed address 0x0B |
| [[LIS3DH]] | `accelerometer` | I²C | Ultra-low-power 3-axis MEMS accelerometer, ±2–±16 g, 8/10/12-bit, 32-level FIFO, two inertial interrupt generators, click detection, aux ADC |
| [[LM25066]] | `power` | I²C, SMBus | Hot-swap controller with PMBus telemetry (VIN, VOUT, IIN, PIN, VAUX, MOSFET temperature), warning limits, averaging, black box, 27 addresses |
| [[LM75B]] | `temperature` | I²C | Digital temperature sensor, 11-bit 0.125 °C, programmable overtemperature shutdown (OS) output with hysteresis and fault queue, eight addresses 0x48–0x4F |
| [[LPS22DF]] | `pressure` | I²C, SPI | MEMS barometric pressure + temperature, 260–1260 hPa, 24-bit, embedded FIFO |
| [[LPS22HB]] | `pressure` | I²C, SPI | MEMS nano absolute pressure sensor 260–1260 hPa, 24-bit pressure and 16-bit temperature, ODR 1–75 Hz, 32-slot FIFO, interrupts; register-identical to the LPS33HW |
| [[LPS28DFW]] | `pressure` | I²C | Dual full-scale digital barometer, 260–1260/4060 hPa, water-resistant, 128-sample FIFO |
| [[LPS33HW]] | `pressure` | I²C, SPI | Water-resistant MEMS pressure + temperature, 260–1260 hPa, 24-bit, IPx8 sealed |
| [[LSM303]] | `accelerometer` | I²C | 3-axis accelerometer (±2–±16 g, FIFO, inertial interrupts, click) + 3-axis magnetometer (±130–±810 µT) e-compass module, two I²C addresses |
| [[LSM6DSL]] | `imu` | I²C, SPI | 6-axis IMU: 3-axis accel (±2–±16 g) + 3-axis gyro (±125–±2000 dps), 4 kB FIFO, wake-up / free-fall / tap / 6D / pedometer / tilt / significant-motion engines |
| [[LTC4151]] | `power` | I²C | Linear Technology LTC4151 high-side monitor: 7–80 V, 12-bit SENSE (81.92 mV FS, 20 µV/LSB), VIN (25 mV/LSB) and ADIN, continuous scan or snapshot, nine addresses 0x67–0x6F, no ID register |
| [[MAG3110]] | `magnetometer` | I²C | Xtrinsic 3-axis digital magnetometer: 16-bit, 0.1 µT/LSB, ODR 0.08–80 Hz with oversampling, user offset registers, die temperature, data-ready INT1, address 0x0E |
| [[MAX17048]] | `power` | I²C | Maxim MAX17048/MAX17049 ModelGauge fuel gauge: cell voltage (78.125 µV/LSb per cell) and SOC (1/256 %), charge rate, ALRT alerts (low SOC, SOC change, voltage window, reset), hibernate/sleep, fixed address 0x36 |
| [[MAX31341]] | `rtc` | I²C | Maxim MAX31341B/C low-current RTC: 180 nA, two alarms, countdown timer, AIN comparator + trickle charger, external clock sync, 64-byte RAM, address 0x69 |
| [[MAX44009]] | `light` | I²C | Ultra-low-power ambient light sensor, 0.045–188 000 lux, exponent + mantissa output, automatic / manual ranging, threshold interrupt with delay timer, addresses 0x4A / 0x4B |
| [[MB85RC]] | `memory` | I²C | MB85RC256V 256 Kbit (32 KiB) FRAM: no write delay, ≥ 10¹² cycles, up to 8 per bus |
| [[MCP2515]] | `comms` | SPI | Stand-alone CAN 2.0B controller; 3 TX + 2 RX buffers; 6 filters; up to 1 Mbit/s |
| [[MCP4XXX]] | `adc_dac` | I²C | Family of sixteen digital potentiometers / rheostats (MCP453X–MCP466X): 7/8-bit, 1 or 2 networks, 5–100 kΩ, increment / decrement, TCON shutdown, General Call; EEPROM parts add NV wiper, general-purpose EEPROM, WiperLock, write protect |
| [[MCP3422]] | `adc_dac` | I²C | 2-channel 18-bit ΔΣ ADC, differential inputs, 2.048 V internal reference, PGA ×1–×8, 3.75–240 SPS, one-shot or continuous, factory-programmed address `0x68`–`0x6F` |
| [[MCP4725]] | `adc_dac` | I²C | 12-bit DAC with EEPROM power-up restore |
| [[MCP4728]] | `adc_dac` | I²C | Quad-channel 12-bit DAC, per-channel V_REF/gain/power-down, EEPROM power-up restore |
| [[MCP7940N]] | `rtc` | I²C | I²C real-time clock/calendar with battery backup input, two alarms, digital trimming, power-fail time-stamps and 64 bytes of battery-backed SRAM, fixed address 0x6F |
| [[MCP9808]] | `temperature` | I²C | ±0.5°C max accuracy digital temperature sensor, 0.5–0.0625°C selectable resolution, 3 programmable boundaries with hysteresis, 8 selectable addresses |
| [[MCP23008]] | `io_expander` | I²C, SPI | 8-bit GPIO expander (MCP23008 I²C / MCP23S08 SPI): per-pin direction, polarity, 100 kΩ pull-ups, interrupt-on-change with INTCAP, 25 mA drive |
| [[MCP23017]] | `io_expander` | I²C | 16-bit bidirectional IO expander, dual-port, per-pin pull-ups and interrupts |
| [[MFRC522]] | `rfid` | SPI, I²C, UART | 13.56 MHz ISO/IEC 14443 A reader/writer; MIFARE Classic/Ultralight + NTAG; 64-byte FIFO; up to 848 kBd |
| [[MLX90614]] | `temperature` | I²C | Melexis MLX90614 IR thermometer: object (−70…+380 °C) and ambient temperature at 0.02 °C, emissivity, FIR/IIR filters, gain, EEPROM slave address, sleep mode, SMBus PEC, I²C 0x5A |
| [[MLX90632]] | `temperature` | I²C | Melexis MLX90632 FIR thermometer: object and ambient temperature from RAM + EEPROM calibration, medical/extended range, 16-bit register addresses, address 0x3A |
| [[MLX90640]] | `temperature` | I²C | Melexis MLX90640 32×24 thermal IR array: chess-pattern subpages, 0.5–64 Hz, 16-bit register addresses, host-side temperature calculation from EEPROM calibration, address 0x33 |
| [[MMA8451Q]] | `accelerometer` | I²C | 14-bit 3-axis accelerometer ±2/±4/±8 g, 32-sample FIFO, freefall/motion, transient, tap, orientation, Auto-SLEEP |
| [[MPL115A2]] | `pressure` | I²C | Miniature I²C digital barometer 50–115 kPa with factory coefficients (a0, b1, b2, c12) and host-side compensation, shutdown and reset pins, address 0x60 |
| [[MPL3115A2]] | `pressure` | I²C | I²C precision pressure sensor with altimetry: 20-bit pressure (0.25 Pa) or altitude, 12-bit temperature, oversampling 1–128, 32-sample FIFO, thresholds/windows and two interrupt pins, address 0x60 |
| [[MPR121]] | `other` | I²C | 12-electrode capacitive touch controller, IRQ interrupt, configurable address 0x5A–0x5D |
| [[MPU-6050]] | `imu` | I²C, SPI | 6-axis IMU: 3-axis gyro (±250–2000 dps), 3-axis accel (±2–16 g), 1024-byte FIFO, DMP; MPU-6050 = I²C only, MPU-6000 adds SPI |
| [[MPU-9250]] | `imu` | I²C, SPI | 9-axis IMU: 3-axis gyro (±250–2000 dps), 3-axis accel (±2–16 g), AK8963 magnetometer (±4800 µT), 512-byte FIFO, DMP |
| [[MPU-9255]] | `imu` | I²C, SPI | 9-axis IMU, pin-compatible MPU-9250 successor: same register map, AK8963 magnetometer (±4800 µT), 512-byte FIFO, DMP, hardware wake-on-motion |
| [[MS5607]] | `pressure` | I²C | TE MS5607-02BA03 barometric pressure (10–2000 mbar) and temperature sensor: 24-bit ADC, OSR 256–4096 (0.54–8.22 ms), PROM calibration (C1–C6, CRC-4), second-order compensation, addresses 0x76/0x77 (CSB) |
| [[MS5611]] | `pressure` | I²C | TE MS5611-01BA03 barometric pressure (10–1200 mbar) and temperature sensor: 24-bit ADC, OSR 256–4096 (0.54–8.22 ms), PROM calibration (C1–C6, CRC-4), second-order compensation, addresses 0x76/0x77 (CSB) |
| [[MX25L12845E]] | `memory` | SPI | 128-Mbit (16 MiB) serial NOR flash: 4 KiB sector erase, 256-byte page program, BlockDevice, protection, OTP serial number |
| [[NEO-6]] | `gnss` | UART, I²C, SPI | u-blox 6 50-channel GPS receiver; 2.5 m accuracy; –162 dBm tracking; NMEA + UBX |
| [[NT7534]] | `display` | SPI | 132×64 monochrome graphic LCD controller/driver, ST7565 command set, 64-step contrast, external booster capacitors |
| [[PCA6408A]] | `io_expander` | I²C, SMBus | Low-voltage 8-bit I/O expander with dual supply rails (level translation), polarity inversion, 25 mA outputs, open-drain INT, RESET pin; no internal pull-ups |
| [[PCA6416A]] | `io_expander` | I²C, SMBus | Low-voltage 16-bit I/O expander (2 × 8-bit ports) with dual supply rails (level translation), polarity inversion, 25 mA outputs, open-drain INT, RESET pin, addresses 0x20–0x21; no internal pull-ups |
| [[PCA9536]] | `io_expander` | I²C, SMBus | 4-bit I/O expander in 8 pins, fixed address 0x41, polarity inversion, 25 mA outputs, always-on weak pull-up, no interrupt/reset pins |
| [[PCA9539]] | `io_expander` | I²C, SMBus | 16-bit I/O expander (2 × 8-bit ports), polarity inversion, 25 mA outputs, open-drain INT, RESET pin, addresses 0x74–0x77, no internal pull-ups |
| [[PCA9541]] | `other` | I²C, SMBus | 2-to-1 I²C-bus master selector for dual-master systems: switchable pass gates, bus recovery / initialization, bus sensor, INT0 / INT1 / INT_IN interrupt logic, RESET, addresses 0x70–0x77 |
| [[PCA9685]] | `led` | I²C | 16-channel 12-bit PWM LED/servo controller: 24–1526 Hz, per-channel ON/OFF phase shift, all-call and sub addresses, 1 MHz I²C, no ID register |
| [[PCD8544]] | `display` | SPI | 84×48 monochrome LCD controller/driver (Nokia 5110 / 3310 modules): bank-addressed RAM, on-chip LCD voltage generator, software contrast, bias and temperature compensation |
| [[PCF2116]] | `display` | I²C | Character LCD controller/driver (1×24, 2×24, 4×12), HD44780-style instruction set, on-chip LCD voltage and bias generation, I²C control bytes, addresses 0x3A–0x3B |
| [[PCF2119]] | `display` | I²C | PCF2119 / PCF2113 character LCD controller/driver with icons (2×16 / 1×32 or 2×12 / 1×24), software-set LCD voltage, temperature compensation, mirroring, 16 user characters, addresses 0x3A–0x3B |
| [[PCF8523]] | `rtc` | I²C | RTC with battery switch-over, 1 alarm (minute/hour/day/weekday), 2 timers (watchdog/countdown), programmable clock output, offset calibration, fixed 0x68 |
| [[PCF85063A]] | `rtc` | I²C | RTC with 5-field alarm, countdown timer, minute / half-minute interrupts, programmable CLKOUT, offset trim, RAM byte, no battery switch-over, fixed 0x51 |
| [[PCF8563]] | `rtc` | I²C | Low-power real-time clock/calendar: BCD time and date, alarm, 8-bit countdown timer, programmable CLKOUT, INT pin, voltage-low detector, fixed address 0x51 |
| [[PCF8566]] | `display` | I²C | Universal LCD driver for low multiplex rates: 24 segments × up to 4 backplanes, bank switching, blink, power-saving mode, write-only I²C at 0x3E–0x3F |
| [[PCF8573]] | `rtc` | I²C | Philips/NXP PCF8573 clock/calendar: minutes, hours, days, months (BCD), 24-bit alarm register, NODA/COMP/POWF flags, time adjust, prescaler reset, power-fail detection, I²C 0x68–0x6B |
| [[PCF8574]] | `io_expander` | I²C | Remote 8-bit quasi-bidirectional I/O expander, up to 16 devices (PCF8574 + PCF8574A) |
| [[PCF8575]] | `io_expander` | I²C | Remote 16-bit quasi-bidirectional I/O expander, Fast mode 400 kHz |
| [[PCF8576]] | `display` | I²C | 40×4 universal LCD segment driver, up to 160 segments, write-only, cascadable up to 16 devices |
| [[PCF8577C]] | `display` | I²C | LCD direct/duplex driver: 32 segments in direct drive or 64 in duplex, display memory bank switching, hardware subaddressing for cascading, write-only I²C at 0x3A |
| [[PCF8578]] | `display` | I²C | LCD row/column driver for dot-matrix graphic displays: 40 outputs, 1:8–1:32 multiplex, 32×40-bit RAM with bank switching, cascadable with PCF8579 |
| [[PCF8579]] | `display` | I²C | LCD column driver for dot-matrix graphic displays (companion of the PCF8578): 40 columns, 1:8–1:32 multiplex, 32×40-bit RAM with bank switching, 4-bit hardware subaddress, cascadable |
| [[PCF8591]] | `adc_dac` | I²C | 8-bit ADC (4-channel, single-ended/differential/mixed) + 8-bit DAC in one package |
| [[PN532]] | `rfid` | I²C | NXP PN532 NFC controller: ISO 14443 A/B, FeliCa, NFC P2P and card emulation; I²C frame protocol with status byte and IRQ pin, UID read and MIFARE/NTAG access, address 0x24 |
| [[QMI8658A]] | `imu` | I²C, SPI | 6-axis IMU: 3-axis gyro (±16–±2048 dps), 3-axis accel (±2–±16 g), 1536-byte FIFO, motion / tap / pedometer / wake-on-motion engines, calibration-on-demand |
| [[RDA5807M]] | `comms` | I²C | Single-chip FM stereo radio tuner with RDS/RBDS; 50–115 MHz; fixed-pointer I²C protocol |
| [[RFM9x]] | `comms` | SPI | RFM95/96/97/98W LoRa transceivers (SX1276); 868/915 or 433/470 MHz, up to +20 dBm, −148 dBm sensitivity |
| [[RRH46410]] | `gas` | I²C | Renesas RRH46410 indoor air quality sensor module: IAQ index, TVOC (mg/m³), ethanol equivalent, eCO₂, command protocol with checksum, INT pin, address 0x38 |
| [[RRH62000]] | `gas` | I²C (UART) | Renesas RRH62000 air quality module: PM1/2.5/10, number bins, TVOC, IAQ, eCO₂, temperature, humidity; 37-byte block with CRC-8, address 0x69, ≥ 1 s access interval |
| [[SAA1064]] | `led` | I²C | Four-digit LED driver with I²C interface: static/dynamic multiplex, 16 current sink outputs up to 21 mA, segment test, power-reset flag, four addresses 0x38–0x3B via ADR voltage |
| [[SCD30]] | `gas` | I²C | Sensirion SCD30 NDIR CO₂ sensor module with humidity and temperature: float32 results with CRC-8, 2–1800 s interval, ASC/FRC calibration, address 0x61 |
| [[SCD40]] | `gas` | I²C | Sensirion SCD40 photoacoustic CO₂ sensor with humidity and temperature: 5 s periodic / 30 s low-power modes, ASC/FRC, 16-bit words with CRC-8, address 0x62 |
| [[SCD41]] | `gas` | I²C | Sensirion SCD41 photoacoustic CO₂ sensor with humidity and temperature: periodic, low-power and single-shot modes, ASC/FRC, address 0x62 |
| [[SD-SPI]] | `memory` | SPI | SD / SDHC / SDXC / microSD card in SPI mode: 512-byte block storage, CRC7/CRC16, multi-block transfers, implements `BlockDevice` |
| [[SGP30]] | `gas` | I²C | Sensirion SGP30 MOx gas sensor: TVOC and CO₂eq at 1 Hz, baseline get/set, absolute-humidity compensation, 1.8 V supply, address 0x58 |
| [[SGP40]] | `gas` | I²C | Sensirion SGP40 MOx VOC sensor: raw signal with humidity compensation, VOC Index via Gas Index Algorithm, self-test, address 0x59 |
| [[SH1106]] | `display` | I²C, SPI | 132×64 monochrome OLED driver/controller: page-addressed RAM, internal charge pump, 256-step contrast, hardware vertical scroll, I²C and 4-wire SPI |
| [[SH1107]] | `display` | I²C, SPI | 128×128 monochrome OLED controller (Waveshare 1.5inch OLED Module (B), unverified): 16 pages × 128 columns, page and vertical addressing, I²C `0x3C`/`0x3D` and 4-wire SPI (DisplayConnection; double-byte commands sent with D/C low) |
| [[SHT31]] | `humidity` | I²C | Sensirion SHT3x-DIS humidity and temperature sensor: single-shot (3 repeatability, stretching on/off) and periodic (0.5–10 mps, ART), CRC-8, heater, status register, I²C 0x44/0x45 |
| [[SHTC3]] | `humidity` | I²C | Humidity and temperature sensor IC: normal and low-power measurements, sleep/wake commands, CRC-8, ID register, fixed address 0x70 |
| [[Si1132]] | `light` | I²C | Silicon Labs Si1132 UV index and ambient light sensor: visible/IR counts, UV index, parameter-RAM command interface, interrupt, address 0x60 |
| [[Si1133]] | `light` | I²C | Silicon Labs Si1133 UV index and ambient light sensor: six configurable channels, 24-bit results, forced/autonomous/burst, interrupt, addresses 0x55 / 0x52 (preliminary datasheet) |
| [[Si1145]] | `light` | I²C | Silicon Labs Si1145/46/47 proximity, UV index and ambient light sensor: IR LED driver with 15 current levels, raw ALS counts, UV index, interrupt, address 0x60 |
| [[Si7021]] | `humidity` | I²C | Silicon Labs Si7021 humidity and temperature sensor: RH 8–12 bit and temperature 11–14 bit, hold/no-hold master, on-chip heater, VDD-low flag, electronic serial number and CRC-8, I²C 0x40 |
| [[Si4703]] | `comms` | I²C | Silicon Labs Si4702/Si4703 FM stereo tuners: 76–108 MHz, seek, volume, soft mute, RDS/RBDS (Si4703), I²C 0x10 |
| [[SK6812RGBW]] | `led` | NeoPixel | Addressable RGBW LED, 32-bit per pixel, single-wire cascade |
| [[SPL06-007]] | `pressure` | I²C | Goertek SPL06-007 barometric pressure (300–1100 hPa) and temperature sensor: 24-bit, factory coefficients, 1–128 Hz, 32-entry FIFO, interrupt, addresses 0x76 / 0x77 |
| [[SPS30]] | `gas` | I²C (UART) | Sensirion SPS30 particulate matter sensor: PM1/2.5/4/10 mass and number concentration, float32 with CRC-8, fan auto-cleaning, address 0x69 |
| [[SSD1306]] | `display` | I²C, SPI | 128×64 monochrome OLED driver/controller: internal charge pump, page/horizontal/vertical addressing, hardware scrolling, 256-step contrast, sleep |
| [[SSD1309]] | `display` | I²C, SPI | 128×64 monochrome OLED controller without charge pump (external VCC; Waveshare 1.54inch/2.42inch modules, unverified), implemented as a thin alias of the SSD1306 driver; different scroll setup layouts, content scroll, GPIO, command lock (implemented) |
| [[SSD1312]] | `display` | I²C, SPI | 128×64 monochrome OLED controller (Waveshare 0.96inch Transparent OLED module, unverified), implemented as a thin alias of the SSD1306 driver; different charge-pump codes, COM-Page/SEG-Page addressing (no horizontal mode), internal IREF, command lock, no documented scroll commands (implemented) |
| [[SSD1315]] | `display` | I²C, SPI | 128×64 monochrome OLED controller (several Waveshare 0.96inch OLED modules, unverified), command-compatible with the SSD1306 and implemented as a thin alias of its driver; adds charge-pump voltages (7.5/8.5/9 V), internal IREF, 2-DCLK pre-charge units, column-windowed scroll setups, content scroll, fade/blink and zoom (implemented) |
| [[SSD1327]] | `display` | I²C, SPI | 128×128 16-gray OLED controller (Waveshare 1.5inch OLED 128×128 and 1.32inch OLED 128×96, unverified): 4-bit pixels, two per RAM byte, external VCC, I²C `0x3C`/`0x3D` and 4-wire SPI (DisplayConnection), write-only |
| [[SSD1331]] | `display` | SPI | 96×64 RGB OLED controller (Waveshare 0.95inch RGB OLED): DisplayConnection without BUSY, 65k-colour framebuffer, hardware line/rectangle/copy/dim/clear, scrolling, parameters sent with D/C# low |
| [[SSD1351]] | `display` | SPI | 128×128 65k-colour (RGB565) OLED controller (Waveshare 1.5inch RGB OLED 128×128 and 1.27inch RGB OLED 128×96, unverified): DisplayConnection (SPI + D/C, RES#), parameters sent with D/C# **high**, command lock must be unlocked with `0xFD 0xB1`, no hardware drawing, write-only |
| [[SSD1675A]] | `display` | SPI | up to 160×296 black/white/red e-paper controller, sold as IL3897 (Waveshare 2.13inch e-Paper V2, unverified; the SSD1675B is excluded): DisplayConnection (SPI + D/C#, RES#, BUSY active high), no internal temperature sensor (host-supplied temperature), 70-byte user LUT (implemented in all languages, not yet tested on hardware) |
| [[SSD1677]] | `display` | SPI | up to 960×680 black/white/red e-paper controller (Waveshare 3.7inch e-Paper and 7.5inch e-Paper HD, unverified; confirmed on a 3.97inch 800×480 panel in ESPHome): SPI + D/C#, RES#, BUSY active high, write-only, 10-bit RAM addresses, 105-byte user LUT (not yet tested on hardware) |
| [[SSD1680]] | `display` | SPI | 176×296 black/white/red e-paper controller (Waveshare 2.7inch e-Paper (B) V2): SPI + D/C#, RES#, BUSY active high, write-only, internal temperature sensor, user LUT (not yet tested on hardware) |
| [[SSD1681]] | `display` | SPI | 200×200 black/white/red e-paper controller (Waveshare 1.54inch e-Paper V2 and (B/C) V2, unverified): SPI + D/C#, RES#, BUSY active high, write-only, internal temperature sensor, user LUT (not yet tested on hardware) |
| [[SSD1683]] | `display` | SPI | 400×300 black/white/red e-paper controller (Waveshare 4.2inch e-Paper (B) V2): DisplayConnection (SPI + D/C#, RES#, BUSY active high), write-only, ~14 s refresh, internal temperature sensor, user LUT |
| [[ST25DV]] | `rfid` | I²C | STMicroelectronics ST25DV04K/16K/64K dynamic NFC Type 5 tag: 512 B–8 KiB EEPROM shared with an RF reader, I²C addresses 0x53/0x57, 256-byte mailbox, GPO interrupts, password sessions |
| [[ST7032]] | `display` | I²C | Character LCD controller/driver (1–2 lines of 8 or 16, e.g. NHD-C0216CiZ): HD44780-compatible plus extension table, booster/contrast on chip, 8 custom characters (ROM option dependent), write-only, address 0x3E |
| [[ST7036]] | `display` | SPI | Character LCD controller/driver (1×8 / 2×16 / 3×16 DOG-series modules, e.g. EA DOGM162W-A): HD44780-compatible plus extension table, booster/contrast on chip, 8 custom characters, write-only 4-wire serial |
| [[ST7565]] | `display` | SPI | 132×64 monochrome graphic LCD controller/driver (EA DOGM128, Adafruit ST7565 breakouts): page-addressed RAM, on-chip booster/regulator, 64-step contrast |
| [[ST7567]] | `display` | I²C, SPI | ST7565-compatible LCD controller with built-in booster capacitors (Mini12864); I²C on the ST7567A/S variants only |
| [[ST7735]] | `display` | SPI | 128×160 colour TFT LCD controller/driver (0.96"–1.8" modules): frame memory on chip, no framebuffer needed, RGB565, panel presets for the common variants; shares the MIPI DCS base with other colour TFT controllers |
| [[ST7789]] | `display` | SPI | 240×320 colour TFT LCD controller/driver (1.14"–2.4" IPS modules): frame memory on chip, no framebuffer needed, RGB565, rotation and panel offsets, hardware scroll; shares the MIPI DCS base with other colour TFT controllers |
| [[ST7796S]] | `display` | SPI | 320×480 colour TFT LCD controller/driver (3.5" and 4.0" modules): frame memory on chip, no framebuffer needed, RGB565, rotation, hardware scroll; shares the MIPI DCS base with other colour TFT controllers |
| [[STDS75]] | `temperature` | I²C | ST STDS75: 9–12-bit temperature (0.5–0.0625 °C), thermostat OS/INT with TOS/THYS, fault tolerance, comparator/interrupt mode, shutdown, I²C 0x48–0x4F |
| [[SX1272]] | `comms` | SPI | Semtech SX1272/SX1273 LoRa transceivers: 860–1020 MHz, 125/250/500 kHz, SF6–12 (SX1273: SF6–9), up to +20 dBm, −137 dBm sensitivity |
| [[TCA9554]] | `io_expander` | I²C, SMBus | 8-bit I/O expander, push-pull outputs, polarity inversion, open-drain INT, fixed 100 kΩ input pull-ups, 8 addresses 0x20–0x27 |
| [[TEA5767]] | `comms` | I²C | NXP TEA5767 single-chip FM stereo radio: 76–108 MHz, PLL tuning with autonomous search, stereo/level/IF-count status, soft mute, HCC, SNC; fixed 5-byte read/write protocol with no registers, address 0x60 |
| [[TMC2130]] | `motor` | SPI | Step/Dir two-phase stepper driver, 256 microsteps, StealthChop/SpreadCycle, StallGuard2 sensorless stall detection, CoolStep, DcStep, direct coil-current mode (`XDIRECT`); no internal step generator |
| [[TMC2208]] | `motor` | UART | Step/Dir two-phase stepper driver family (TMC2202/2208/2224), 256 microsteps, StealthChop2/SpreadCycle, UART register control with internal step generator (`VACTUAL`), diagnostics |
| [[TMC2209]] | `motor` | UART | Step/Dir two-phase stepper driver, 256 microsteps, StealthChop2/SpreadCycle, StallGuard4 sensorless stall detection, CoolStep, 4-node UART addressing, internal step generator (`VACTUAL`) |
| [[TMC5160]] | `motor` | SPI, UART | Stepper motor controller/driver with internal SixPoint ramp generator (positioning/velocity modes), external-MOSFET power stage (8–60 V), StealthChop2/SpreadCycle, StallGuard2 (automatic stall stop), CoolStep, DcStep, reference switches, ABN encoder interface |
| [[TMP007]] | `temperature` | I²C | Contactless IR thermopile sensor with on-chip math engine: object and die temperature at 0.03125 °C/LSB, 0.26–4 s conversion/averaging, four limits, ALERT pin (INT/COMP), I²C 0x40–0x47 |
| [[TMP102]] | `temperature` | I²C | TI TMP102: 12/13-bit temperature (0.0625 °C), thermostat ALERT (comparator/interrupt), conversion rate, one-shot, shutdown, I²C 0x48–0x4B |
| [[TMP117]] | `temperature` | I²C, SMBus | ±0.1°C max accuracy RTD-replacement digital temperature sensor, 16-bit/0.0078125°C resolution, EEPROM-persisted config/limits, 4 selectable addresses |
| [[TPIC6B595]] | `io_expander` | SiPo | Power logic 8-bit shift register, 50V/150mA open-drain outputs, cascadable, avalanche-clamped |
| [[TSL2561]] | `light` | I²C | Light-to-digital converter with two photodiodes (visible+IR and IR), 1×/16× gain, 13.7/101/402 ms integration, threshold interrupt, addresses 0x29/0x39/0x49 |
| [[TSL2591]] | `light` | I²C | ams OSRAM TSL2591 high-dynamic-range ambient light sensor (600M:1): dual 16-bit channels, 4 gains, 100–600 ms integration, lux via the ams formula, interrupt, address 0x29 |
| [[UC1611s]] | `display` | I²C, SPI | 240×128 black/white STN/FSTN LCD controller-driver (EA DOGXL240-7): charge pump and software contrast on chip, command/data in the I²C address (two connections), 1-bit framebuffer, hardware scroll, partial display |
| [[UC1701]] | `display` | SPI | 132×64 monochrome graphic LCD controller/driver (EA DOGS102), ST7565 command set, built-in booster, temperature compensation |
| [[UC8159]] | `display` | SPI | 600×448 seven-colour (ACeP) e-paper controller (Waveshare 5.65inch e-Paper (F)): DisplayConnection, 4 bpp frame, ~30 s refresh, half-duplex reads (status, temperature, low power, VCOM) |
| [[UC8176]] | `display` | SPI | 400×300 white/black/red e-paper controller (same silicon as [[IL0398]]; no Waveshare module confirmed, 4.2inch V2 mapping unresolved): DisplayConnection (SPI + D/C#, RES#, BUSY_N), UC8276C-family command set without `AUTO`, half-duplex reads (implemented in all languages, not yet tested on hardware) |
| [[UC8179]] | `display` | SPI | 800×600 black/white/red e-paper controller (Waveshare 7.5inch V2 / (B) V2, 5.83inch V2 — unverified): DisplayConnection (SPI + D/C#, RES#, BUSY_N), PON/DRF/POF update, half-duplex reads (not yet tested on hardware) |
| [[UC8276C]] | `display` | SPI | 400×300 black/white/red e-paper controller: DisplayConnection (SPI + D/C#, RES#, BUSY_N), ~17 s refresh, half-duplex reads (status, temperature, revision, VCOM, OTP) |
| [[VCNL4040]] | `light` | I²C | Vishay VCNL4040 proximity and ambient light sensor: 16-bit ALS, white channel, shared interrupt, active force mode, address 0x60 |
| [[VCNL4200]] | `light` | I²C | Vishay VCNL4200 proximity (up to 1.5 m) and 16-bit ambient light sensor: white channel, shared interrupt, sunlight cancellation, address 0x51 |
| [[VEML6070]] | `light` | I²C | Vishay VEML6070 UVA sensor: 16-bit result read from addresses 0x38/0x39, RSET-defined refresh time, ACK alert via ARA |
| [[VEML6075]] | `light` | I²C | Vishay VEML6075 UVA/UVB sensor with visible/IR compensation channels for the UV index: 16-bit, 50–800 ms integration, address 0x10 |
| [[VEML7700]] | `light` | I²C | High-accuracy 16-bit ambient light sensor with white channel, programmable gain/integration time, threshold window, power saving modes, fixed address 0x10 |
| [[VL53L0X]] | `tof` | I²C | 940 nm Time-of-Flight laser ranging, up to 2 m, 20–200 ms timing budget, 4 ranging profiles, threshold interrupts, programmable (volatile) address, default 0x29 |
| [[VL53L1X]] | `tof` | I²C | 940 nm long-distance Time-of-Flight laser ranging, up to 4 m / 50 Hz, short/long distance modes, 15–500 ms timing budget, programmable 4×4–16×16 ROI, threshold interrupts, programmable (volatile) address, default 0x29; shares `VL53Base` with the VL53L0X |
| [[VL6180X]] | `tof` | I²C | ST VL6180X: 0–100 mm time-of-flight range in mm, ambient light (lux, 8 gains), single-shot/continuous/interleaved, thresholds + interrupt, offset/crosstalk, programmable address, 16-bit registers, I²C 0x29 |
| [[WS2812B]] | `led` | NeoPixel | Addressable RGB LED, 24-bit per pixel, single-wire cascade |
| [[WS2814]] | `led` | NeoPixel | Addressable RGBW LED, 32-bit per pixel, RGBW wire order, 12 V/24 V supply, dual input |

This table lists every chip with a spec, not just implemented ones — see the [[Home]] page for the per-platform implementation matrix.

More chips are tracked in the [open issues](https://github.com/tuhde/Periph/issues).
