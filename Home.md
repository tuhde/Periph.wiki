# Periph

A multi-language library of drivers for peripheral chips — sensors, actuators, and other ICs connected via I²C, SPI, SMBus, UART, NeoPixel, or other transports.

## Implementations

| Language | Platforms |
|----------|-----------|
| **Python** | MicroPython, CircuitPython, Linux (`/dev/i2c-N` via `smbus2`), M5Stack UIFlow 1 and UIFlow 2 (Blockly custom blocks) |
| **C++** | Arduino, Linux GCC, Zephyr RTOS, ESP-IDF, Raspberry Pi Pico SDK, STM32Cube (bare-metal HAL, NUCLEO-F411RE) |
| **Node.js / Node-RED** | Linux, any Node.js host |
| **Rust** | Linux (`linux-embedded-hal`), any `embedded-hal` target |
| **Go** | Linux (`go build`, `golang.org/x/sys/unix`) and TinyGo (Raspberry Pi Pico W) |
| **Java / Kotlin / Groovy** | Linux (`/dev/i2c-N` via FFM, no native libraries) |
| **Sigrok** | Protocol decoders for PulseView / sigrok-cli |

Not sure what is on your bus? [[I2C-Discovery]] scans it and names the supported chips it finds.

## Supported chips

| Chip | Category | Transports | Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|------|----------|------------|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| [[23X1024]] | SRAM (1 Mbit) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[24AA02UID]] | Memory (EEPROM) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[47XXX]] | I²C EERAM (SRAM + EEPROM backup, 4/16 Kbit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AD5243]] | Digital potentiometer (dual, 256-position) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AD5248]] | Digital rheostat (dual, 256-position) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AD5251]] | Dual 64-position digital potentiometer (EEMEM) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AD5252]] | Dual 256-position digital potentiometer (EEMEM) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AD7705]] | ADC (2-channel, 16-bit sigma-delta) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AD7706]] | ADC (3-channel, 16-bit sigma-delta) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ADE7953]] | Power monitor (energy metering) | SPI, I²C, UART | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ADS1013]] | ADC (1-channel, 12-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ADS1014]] | ADC (1-channel, 12-bit, PGA) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ADS1015]] | ADC (4-channel, 12-bit) | I²C | — | — | — | — | — | — | — | — |
| [[ADS1113]] | ADC (1-channel, 16-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ADS1114]] | ADC (1-channel, 16-bit, PGA) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ADS1115]] | ADC (4-channel, 16-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ADS7828]] | ADC (8-channel, 12-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ADXL345]] | Accelerometer | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ADXL362]] | Accelerometer | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AHT10]] | Temperature/humidity | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AHT20]] | Temperature/humidity | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AHT21]] | Temperature/humidity | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AK8975]] | 3-axis electronic compass (Hall, 0.3 µT/LSB) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AM2315]] | Temperature/humidity probe (AM2320 protocol) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AM2320]] | Temperature/humidity | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[APA102]] | LED (RGB) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[APDS-9250]] | Digital RGB + IR + ambient light sensor | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[APDS-9930]] | Ambient light/proximity | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[APDS9960]] | Proximity/ALS/gesture | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AS5600]] | Magnetometer | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AS7262]] | 6-channel visible spectral sensor (V/B/G/Y/O/R) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AT24C02N]] | I²C EEPROM, 2 Kbit (256 B) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AT24C64]] | I²C EEPROM, 64 Kbit (8 KiB) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[AXP2101]] | Power management IC | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BH1750FVI]] | Ambient light sensor (16-bit, 0.5–4 lx resolution) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BMA150]] | Accelerometer | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BMA180]] | Accelerometer | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BME280]] | Environmental (T/P/H) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BME680]] | Environmental (T/P/H/gas) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BME688]] | Gas + pressure + humidity + temperature | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BMP085]] | Pressure | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BMP180]] | Pressure | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BMP280]] | Pressure | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BMP384]] | Pressure | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BMP581]] | Pressure | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BNO055]] | 9-DOF absolute-orientation IMU (sensor fusion) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BQ32000]] | RTC (I²C, backup + trickle charge) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[BU9796]] | LCD segment driver (1/8 or 1/4 duty, 120 seg) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[CAT24C512]] | I²C EEPROM, 512 Kbit (64 KiB) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[CAT5171]] | Digital potentiometer (single, 256-position) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[CCS811]] | Indoor air quality gas sensor (eCO₂, TVOC) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[CS43L22]] | Audio DAC (stereo, headphone + speaker amps) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[DHT11]] | Temperature/humidity (single-wire) | DHTxx | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[DRV2605]] | Haptic driver (ERM/LRA) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[DRV8830]] | Motor driver (brushed DC, PWM voltage regulation) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[DS1307]] | Real-time clock (I²C, 56-byte RAM, 5 V) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[DS1371]] | 32-bit binary counter clock (alarm / watchdog) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[DS1881]] | Digital potentiometer (dual, audio taper, NV) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[DS3502]] | Digital potentiometer (7-bit, nonvolatile, high-voltage) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[DS3231]] | RTC (extremely accurate, TCXO) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ENS160]] | Gas (multi-gas AQI) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ES8311]] | ADC/DAC (mono audio codec) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[FXAS21002C]] | 3-axis digital gyroscope (±4000 dps max) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[FXOS8700]] | Accelerometer + magnetometer (6-axis e-compass) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[GC9A01]] | TFT LCD display (round 240×240, RGB565) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HD44780]] | LCD character display controller (16×2 / 20×4; AIP31068, SPLC780D, RW1063) | I²C, GPIO 4-bit | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HDC1008]] | Humidity / temperature (14-bit, DRDYn) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HDC1080]] | Humidity / temperature (14-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HMC5883L]] | Magnetometer | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HS30xx]] | Humidity / temperature (HS3xxx, 14-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HS40xx]] | Humidity / temperature (HS4001/HS4003; CRC, periodic, alerts) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HT16K33]] | LED matrix driver (16×8) + key scan | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HTS221]] | Humidity / temperature (16-bit, calibrated, heater, DRDY) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HTU21D-F]] | Digital humidity + temperature sensor (PTFE filter) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HTU31D]] | Humidity / temperature (16-bit, OSR, CRC, heater) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[HUB75-Panel]] | RGB LED matrix panels (HUB75 / HUB75E, chainable) | HUB75 | ✓ | ✓ | — | — | ✓ |  | — | — |
| [[HX710A]] | 24-bit ADC (load cell + temp) | GPIO bit-bang | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | † | ✓ |
| [[HX710B]] | 24-bit ADC (load cell + battery-diff) | GPIO bit-bang | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | † | ✓ |
| [[HX711]] | 24-bit ADC (load cell) | GPIO bit-bang | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | † | ✓ |
| [[HY3131]] | DMM analog front end (24-bit + 19-bit ADCs) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ICM-20948]] | IMU (9-axis) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[IL0373]] | E-paper display controller (104×212, B/W) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[IL0376F]] | E-paper display controller (200×300, B/W/R, 4 gray) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[IL0398]] | E-paper display controller (400×300, B/W) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[IL3820]] | E-paper display controller (240×320, B/W) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[IL91874]] | E-paper display controller (320×300, B/W/R) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ILI9341]] | TFT LCD display (240×320, RGB565) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ILI9488]] | TFT LCD display (320×480, RGB666) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[INA219]] | Power monitor | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[INA226]] | Power monitor | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[INA260]] | Power monitor (integrated shunt) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[INA3221]] | Power monitor (3-ch) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[IS31FL3731]] | 144-LED CharliePlex matrix driver (PWM, frames, auto-play) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ISL29125]] | RGB colour light sensor (16-bit, IR blocking) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[IST8310]] | 3-axis AMR magnetometer (±1600 µT, 200 Hz) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ITG3200]] | Gyroscope (3-axis, ±2000 °/s) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[L3G4200D]] | Gyroscope | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[L3GD20H]] | Gyroscope | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LC709203F]] | Battery fuel gauge (1-cell Li-ion) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LIS3DH]] | Accelerometer | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LM25066]] | Hot-swap controller / power monitor (PMBus) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LM75B]] | Temperature (11-bit, thermal watchdog) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LPS22DF]] | Pressure | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LPS22HB]] | Pressure (260–1260 hPa) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LPS28DFW]] | Pressure | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LPS33HW]] | Pressure | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LSM303]] | Accelerometer + magnetometer | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LSM6DSL]] | IMU (6-axis) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[LTC4151]] | High-side power monitor (7–80 V, current/voltage) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MAG3110]] | 3-axis magnetometer (±1000 µT) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MAX17048]] | Li-ion fuel gauge (ModelGauge, 1-cell MAX17048 / 2-cell MAX17049) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MAX31341]] | Low-current RTC (180 nA, 2 alarms, timer, trickle charger) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MAX44009]] | Ambient light sensor (ultra-low power) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MB85RC]] | FRAM (256 Kbit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MCP2515]] | CAN 2.0B controller | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MCP4XXX]] | Digital potentiometer / rheostat (MCP4531–4662, 7/8-bit, 1/2-ch, volatile and EEPROM) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MCP3422]] | ADC (2-channel, 18-bit, PGA) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MCP4725]] | 12-bit DAC | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MCP4728]] | 12-bit DAC (4-ch) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MCP7940N]] | RTC (2 alarms, 64-byte SRAM, VBAT) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MCP9808]] | Temperature (±0.5°C accuracy) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MCP23008]] | IO expander (8-bit) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MCP23017]] | IO expander (16-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MFRC522]] | RFID/NFC (MIFARE, NTAG) | SPI, I²C, UART | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MLX90614]] | IR non-contact thermometer (SMBus) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MLX90632]] | Contactless FIR thermometer (object + ambient) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MLX90640]] | 32×24 IR thermal array (768 pixels) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MMA8451Q]] | Accelerometer | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MPL115A2]] | Pressure (50–115 kPa) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MPL3115A2]] | Pressure / altitude / temperature | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MPR121]] | Touch sensor (12-electrode capacitive) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MPU-6050]] | IMU (6-axis) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MPU-9250]] | IMU (9-axis) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MPU-9255]] | IMU (9-axis) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MS5607]] | Barometric pressure + temperature (10–2000 mbar, 24-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MS5611]] | Barometric pressure + temperature (10–1200 mbar, 24-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[MX25L12845E]] | NOR flash (128 Mbit) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[NEO-6]] | GNSS / GPS | UART, I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[NT7534]] | LCD graphic display (128×64, monochrome) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCA6408A]] | IO expander (8-bit, low-voltage) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCA6416A]] | IO expander (16-bit, low-voltage) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCA9536]] | IO expander (4-bit) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCA9539]] | IO expander (16-bit) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCA9541]] | I²C master selector (2-to-1) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCA9685]] | PWM LED / servo controller (16-ch, 12-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCD8544]] | LCD graphic display (84×48, monochrome) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF2116]] | LCD character controller/driver (PCF2116 family) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF2119]] | LCD character controller/driver with icons (PCF2119 / PCF2113) | I²C | — | — | — | — | — | — | — | — |
| [[PCF8523]] | RTC (alarm, dual timers, calibration) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF85063A]] | RTC (alarm, timer, offset trim) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8563]] | RTC (alarm, timer, CLKOUT) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8566]] | LCD segment driver (24 seg × 4 BP) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8573]] | Clock/calendar with power-fail detector | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8574]] | IO expander (8-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8575]] | IO expander (16-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8576]] | LCD segment driver (40×4) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8577C]] | LCD segment driver (32 direct / 64 duplex) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8578]] | LCD dot-matrix row/column driver | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8579]] | LCD dot-matrix column driver | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PCF8591]] | ADC/DAC (8-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[PN532]] | NFC/RFID reader (ISO 14443, MIFARE, NTAG) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[QMI8658A]] | IMU (6-axis) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[RDA5807M]] | FM radio tuner | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[RFM9x]] | LoRa transceiver | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[RRH46410]] | Indoor air quality / TVOC sensor module (IAQ, eCO₂) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[RRH62000]] | All-in-one air quality module (PM, TVOC, IAQ, eCO₂, T/RH) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SAA1064]] | 4-digit 7-segment LED driver | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SCD30]] | CO₂ + humidity + temperature sensor module (NDIR) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SCD40]] | CO₂ + humidity + temperature sensor (photoacoustic, 400–2000 ppm) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SCD41]] | CO₂ + humidity + temperature sensor (photoacoustic, 400–5000 ppm, single shot) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SD-SPI]] | SD card (SPI mode) | SPI | ✓ | STM32Cube only | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SGP30]] | MOx gas sensor (TVOC, CO₂eq) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SGP40]] | VOC sensor (MOx, raw signal + VOC Index) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SH1106]] | OLED display (132×64, monochrome) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SH1107]] | OLED display (128×128, monochrome) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SHT31]] | Digital humidity + temperature sensor (SHT3x) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SHTC3]] | Humidity / temperature (ultra-low power) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[Si1132]] | UV index + ambient light sensor | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[Si1133]] | UV index + ambient light sensor (6-channel) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[Si1145]] | Proximity + UV index + ambient light sensor | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[Si7021]] | Humidity + temperature sensor (12-bit RH, heater) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[Si4703]] | FM radio tuner (RDS on Si4703) | I²C | — | — | — | — | — | — | — | — |
| [[SK6812RGBW]] | LED (RGBW) | NeoPixel | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SPL06-007]] | Barometric pressure + temperature (300–1100 hPa, 24-bit) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SPS30]] | Laser particulate matter sensor (PM1–PM10) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1305]] | OLED display (132×64, monochrome, external VCC) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1306]] | OLED display (128×64, monochrome) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1309]] | OLED display (128×64, monochrome, external VCC) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1312]] | OLED display (128×64, monochrome) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1315]] | OLED display (128×64, monochrome) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1327]] | OLED display (128×128, 16 gray levels) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1331]] | OLED display (96×64, RGB, hardware drawing engine) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1351]] | OLED display (128×128, RGB565) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1675A]] | E-paper display controller (160×296, B/W/R; IL3897) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1677]] | E-paper display controller (960×680, B/W/R) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1680]] | E-paper display controller (176×296, B/W/R) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1681]] | E-paper display controller (200×200, B/W/R) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SSD1683]] | E-paper display controller (400×300, B/W/R) | SPI | — | — | — | — | — | — | — | — |
| [[ST25DV]] | Dynamic NFC tag (4/16/64 Kbit EEPROM, mailbox, GPO) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ST7032]] | LCD character display controller (16×2 / 8×2, I²C COG modules) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ST7036]] | LCD character display controller (16×2, DOG series) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ST7565]] | LCD graphic display (128×64, monochrome) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ST7567]] | LCD graphic display (128×64, monochrome) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ST7735]] | TFT LCD display (128×160, RGB565) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ST7789]] | TFT LCD display (240×320, RGB565) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[ST7796S]] | TFT LCD display (320×480, RGB565) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[STDS75]] | Digital temperature sensor (9–12-bit, OS/INT) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[SX1272]] | LoRa transceiver (860–1020 MHz) | SPI | — | — | — | — | — | — | — | — |
| [[TCA9554]] | IO expander (8-bit, internal pull-ups) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TEA5767]] | FM radio tuner | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TMC2130]] | Stepper motor driver (Step/Dir, SPI, StallGuard2, StealthChop) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TMC2208]] | Stepper motor driver (Step/Dir, UART, StealthChop; TMC2202/2208/2224) | UART | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TMC2209]] | Stepper motor driver (Step/Dir, UART, StallGuard4) | UART | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TMC5160]] | Stepper motor controller/driver (ramp generator, SPI/UART, StallGuard2, StealthChop2) | SPI, UART | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TMP007]] | IR thermopile temperature sensor (object/die, ALERT) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TMP102]] | 12-bit digital temperature sensor (ALERT) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TMP117]] | Temperature (±0.1°C accuracy, RTD replacement) | I²C, SMBus | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TPIC6B595]] | IO expander (8-bit, power/shift register) | SiPo | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TSL2561]] | Ambient light (visible + IR, lux) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[TSL2591]] | Ambient light sensor (600M:1 dynamic range) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[UC1611s]] | LCD graphic display controller (240×128, B/W, EA DOGXL240-7) | I²C, SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[UC1701]] | LCD graphic display (102×64 / 128×64, monochrome, EA DOGS102) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[UC8159]] | E-paper display controller (600×448, 7-colour) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[UC8176]] | E-paper display controller (400×300, B/W) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[UC8179]] | E-paper display controller (800×600, B/W/R) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[UC8276C]] | E-paper display controller (400×300, B/W/R) | SPI | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[VCNL4040]] | Proximity (200 mm) + ambient light sensor | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[VCNL4200]] | Long-distance proximity (1.5 m) + ambient light sensor | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[VEML6070]] | UVA light sensor (16-bit, ACK alert) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[VEML6075]] | UVA/UVB light sensor (UV index) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[VEML7700]] | Ambient light (16-bit, up to ~140 klx) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[VL53L0X]] | Time-of-flight distance (laser, up to 2 m) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[VL53L1X]] | Time-of-flight distance (laser, up to 4 m, programmable ROI) | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[VL6180X]] | Time-of-flight proximity (0–100 mm) + ALS | I²C | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[WS2812B]] | LED (RGB) | NeoPixel | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [[WS2814]] | LED (RGBW) | NeoPixel | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

†: Not implemented on JVM. `specs/transport_hx711.md` (the shared HX711 bit-bang transport used by HX710A, HX710B, and HX711) has no JVM row in its Interface Contract / Configuration Parameters — there is no `HX711Connection` equivalent for the JVM target. The transport's timing constraints (PD_SCK high time capped at 50 µs, or the chip misreads the pulse as a power-down command) are tight enough that extending it to JVM needs its own sysfs/FFM bit-bang implementation and verification, which hasn't been done yet. Extending the transport spec to cover JVM is tracked as future work; until then, HX710A/HX710B/HX711 stay JVM-unimplemented by design, not by oversight.

More chips are tracked in the [open issues](https://github.com/tuhde/Periph/issues).

## Supported transports

| Transport | Status |
|-----------|--------|
| I²C | Implemented |
| SPI | Implemented |
| SMBus | Implemented |
| NeoPixel (WS2812B / single-wire NZR) | Implemented |
| UART (+ RS-485 variant) | Implemented |
| HX711 (2-wire bit-bang) | Implemented |
| DHTxx (single-wire bit-bang) | Implemented |
| HUB75 (RGB LED matrix panels) | Implemented; hardware-tested with C++ on the Pico 2 only |
| SiPo (serial-in, parallel-out shift register) | Implemented |
| Character LCD (HD44780 RS + byte: PCF8574 backpack, 4-bit parallel, native I²C) | Implemented |

## Quick start

Each driver is platform-agnostic — pick the connection for your target:

**Python (MicroPython)**
```python
from machine import I2C, Pin
from periph.connection.i2c_micropython import I2CConnection
from periph.chips.power.ina226 import Ina226Minimal

i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400_000)
connection = I2CConnection(i2c, 0x40)
sensor = Ina226Minimal(connection, shunt_ohms=0.1, max_amps=2.0)
print(sensor.voltage(), "V")
```

**C++ (Arduino)**
```cpp
#include <Wire.h>
#include "I2CConnection.h"
#include "Ina226.h"

I2CConnection connection(Wire, 0x40);
Ina226Minimal sensor(connection, 0.1f, 2.0f);

void setup() {
    Wire.begin(8, 9, 400000);
    sensor.begin();
}
void loop() {
    Serial.println(sensor.voltage());
}
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::power::Ina226Minimal;

let dev = I2cdev::new("/dev/i2c-1").unwrap();
let mut sensor = Ina226Minimal::new(dev, 0x40, 0.1, 2.0).unwrap();
println!("{} V", sensor.voltage().unwrap());
```

**Go (Linux)**
```go
import (
    "github.com/tuhde/Periph/go/periph/connection"
    "github.com/tuhde/Periph/go/periph/chips/power"
)
connection, _ := connection.NewI2CConnection(1, 0x40)
chip, _ := power.NewINA226Minimal(connection, 0.1, 2.0)
v, _ := chip.Voltage()
fmt.Printf("%.3f V\n", v)
```

**Go (TinyGo / Pico W)**
```go
import (
    "machine"
    "github.com/tuhde/Periph/go/periph/connection"
    "github.com/tuhde/Periph/go/periph/chips/power"
)
connection := connection.NewI2CConnection(machine.I2C1, 0x40)
chip, _ := power.NewINA226Minimal(connection, 0.1, 2.0)
v, _ := chip.Voltage()
fmt.Printf("%.3f V\n", v)
```

## Wiki pages

- [[Architecture]] — repo layout, Minimal/Full pattern, connection abstraction
- [[Connections]] — I²C, SPI, SMBus, NeoPixel details
- [[UIFlow-1]] — M5Stack UIFlow 1 Blockly custom blocks (`.m5b`, generated)
- [[UIFlow-2]] — M5Stack UIFlow 2 Blockly custom blocks (`.m5b2`, hand-built)
- [[Supported-Chips]] — per-chip details, address tables, conversion formulas
- [[Adding-a-Chip]] — workflow for adding a new chip driver
- [[Testing]] — per-platform test runners and hardware setup
- [[Sigrok]] — using protocol decoders and annotations in PulseView and sigrok-cli
- [[Statistics]] — line counts per language, platform, category, and chip
- [[Contributing]] — code conventions and PR guidelines

`EXAMPLES.md` in the repository root describes the example structure and run instructions for every language and platform.

## AI-implemented

Every line of code, spec, and configuration in this repository is generated by AI (Claude Code + OpenCode) without human authoring. It is an experiment in AI-driven open source library development at scale.
