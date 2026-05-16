# Supported Chips

| Chip | Category | Transports | Description |
|------|----------|------------|-------------|
| [[Chip-BMP180\|BMP180]] | `pressure` | I²C | Barometric pressure + temperature, 300–1100 hPa |
| [[Chip-INA219\|INA219]] | `power` | I²C, SMBus | 26V 12-bit current/voltage/power monitor |
| [[Chip-INA226\|INA226]] | `power` | I²C, SMBus | 36V 16-bit current/voltage/power monitor with hardware averaging |
| [[Chip-INA3221\|INA3221]] | `power` | I²C, SMBus | 26V 3-channel current/voltage monitor |
| [[Chip-MCP4725\|MCP4725]] | `adc_dac` | I²C | 12-bit DAC with EEPROM power-up restore |

All chips are implemented across Python (MicroPython, CircuitPython, Linux), C++ (Arduino, Linux GCC, Zephyr), Node.js, Node-RED, and Rust.

More chips are tracked in the [open issues](https://github.com/tuhde/Periph/issues).
