# Supported Chips

| Chip | Category | Transports | Description |
|------|----------|------------|-------------|
| [[BMP180]] | `pressure` | I²C | Barometric pressure + temperature, 300–1100 hPa |
| [[INA219]] | `power` | I²C, SMBus | 26V 12-bit current/voltage/power monitor |
| [[INA226]] | `power` | I²C, SMBus | 36V 16-bit current/voltage/power monitor with hardware averaging |
| [[INA3221]] | `power` | I²C, SMBus | 26V 3-channel current/voltage monitor |
| [[MCP4725]] | `adc_dac` | I²C | 12-bit DAC with EEPROM power-up restore |
| [[PCF8575]] | `io_expander` | I²C | Remote 16-bit quasi-bidirectional I/O expander, Fast mode 400 kHz |

All chips are implemented across Python (MicroPython, CircuitPython, Linux), C++ (Arduino, Linux GCC, Zephyr), Node.js, Node-RED, and Rust.

More chips are tracked in the [open issues](https://github.com/tuhde/Periph/issues).
