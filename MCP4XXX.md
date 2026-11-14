# MCP4XXX (MCP453X / 454X / 455X / 456X / 463X / 464X / 465X / 466X)

**Manufacturer:** Microchip Technology
**Category:** ADC / DAC (digital potentiometer / rheostat)
**Transports:** I²C
**Datasheets:** `datasheets/adc_dac/mcp4xxx.pdf` (volatile parts, DS22096B), `datasheets/adc_dac/mcp4xxx_nv.pdf` (non-volatile parts, DS22107B)
**Spec:** `specs/adc_dac/mcp4xxx.md`

## Overview

Family of sixteen digital potentiometers (X1) and rheostats (X2) with I²C (100 kHz / 400 kHz / 3.4 MHz): 7-bit (129 steps) or 8-bit (257 steps) resistor networks, one or two networks, RAB 5 / 10 / 50 / 100 kΩ (ordered), wiper resistance ≈ 75 Ω. Commands for wiper read / write and **increment / decrement**, a TCON register to disconnect terminals (shutdown), and an optional General Call for synchronous updates. The **volatile** parts (453X / 455X / 463X / 465X) power up at mid-scale; the **non-volatile** parts (454X / 456X / 464X / 466X) keep the power-up wiper in EEPROM and add ten general-purpose EEPROM registers, a STATUS register, **WiperLock** and EEPROM write protect (changed with high-voltage commands). One driver (selected by a `part` argument) serves all sixteen parts.

## Variants

| Part | Networks | Type | Resolution | Memory | Addresses (7-bit) | Address pins |
|------|----------|------|------------|--------|-------------------|--------------|
| MCP4531 | 1 | Potentiometer | 7-bit | RAM | `0x2E`–`0x2F` | A0 |
| MCP4532 | 1 | Rheostat | 7-bit | RAM | `0x58`–`0x5B` | A1, A0 |
| MCP4551 | 1 | Potentiometer | 8-bit | RAM | `0x2E`–`0x2F` | A0 |
| MCP4552 | 1 | Rheostat | 8-bit | RAM | `0x58`–`0x5B` | A1, A0 |
| MCP4631 | 2 | Potentiometer | 7-bit | RAM | `0x28`–`0x2F` | A2, A1, A0 |
| MCP4632 | 2 | Rheostat | 7-bit | RAM | `0x58`–`0x5B` | A1, A0 |
| MCP4651 | 2 | Potentiometer | 8-bit | RAM | `0x28`–`0x2F` | A2, A1, A0 |
| MCP4652 | 2 | Rheostat | 8-bit | RAM | `0x58`–`0x5B` | A1, A0 |
| MCP4541 | 1 | Potentiometer | 7-bit | EEPROM | `0x2E`–`0x2F` | A0 |
| MCP4542 | 1 | Rheostat | 7-bit | EEPROM | `0x58`–`0x5B` | A1, A0 |
| MCP4561 | 1 | Potentiometer | 8-bit | EEPROM | `0x2E`–`0x2F` | A0 |
| MCP4562 | 1 | Rheostat | 8-bit | EEPROM | `0x58`–`0x5B` | A1, A0 |
| MCP4641 | 2 | Potentiometer | 7-bit | EEPROM | `0x28`–`0x2F` | A2, A1, A0 (+ WP pin) |
| MCP4642 | 2 | Rheostat | 7-bit | EEPROM | `0x58`–`0x5B` | A1, A0 |
| MCP4661 | 2 | Potentiometer | 8-bit | EEPROM | `0x28`–`0x2F` | A2, A1, A0 (+ WP pin) |
| MCP4662 | 2 | Rheostat | 8-bit | EEPROM | `0x58`–`0x5B` | A1, A0 |

A0 shares a pin with the high-voltage-command input and is latched at power-up. No identity register, so discovery cannot confirm the chip or the part; a one-byte write is a command (increment / decrement move the wiper), so all entries are write-sensitive.

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Resolution | 7-bit (128 resistors) or 8-bit (256 resistors) |
| End-to-end resistance | 5 / 10 / 50 / 100 kΩ (±20 %) |
| Wiper resistance | 75 Ω typical (160 Ω max at 5.5 V) |
| Power-up wiper | mid-scale (volatile parts) / EEPROM value (NV parts) |
| EEPROM (NV parts) | write cycle 5 ms typ / 10 ms max, 1 000 000 cycles, 10 general-purpose 9-bit registers |
| Supply | volatile 1.8–5.5 V, NV 2.7–5.5 V (operation from 1.8 V) |
| Terminal current | ≤ 2.5 mA |
| Interface | I²C ≤ 400 kHz (HS mode 3.4 MHz not used) |

## Sensible defaults

`part` = `"MCP4532"`, RAB = 10 kΩ, RW = 75 Ω; the wipers stay at their power-up value until written; all terminals connected; Minimal never touches the EEPROM.

## Minimal vs Full

- **Minimal** — `set_wiper(code, channel)`, `get_wiper(channel)`, `set_resistance(ohms, channel)`, `get_resistance(channel)` (volatile wiper only).
- **Full** — adds ratio helpers, W–A resistance (potentiometer parts), `set_both` (dual), `increment` / `decrement` (one continuous transaction), `shutdown` / `resume`, `set_terminals`, `get_tcon`, `set_general_call`, `reset`, raw register access, `set_rab` and, on the non-volatile parts, `read_status`, `wait_ready`, `get_nv_wiper` / `set_nv_wiper` / `store_wiper`, `read_data` / `write_data`, `is_wiper_locked`, `is_write_protected`, and (with a high-voltage control pin) `set_wiper_lock` / `set_write_protect`.

## Quick start

**Python**
```python
from periph.connection.i2c_auto import I2CConnection
from periph.chips.adc_dac.mcp4xxx import Mcp4xxxMinimal
import time

connection = I2CConnection(0x58)
pot = Mcp4xxxMinimal(connection, part='MCP4532', r_ab=10000.0, r_wiper=75.0)  # Create MCP4XXX driver, (connection, part='MCP4532', r_ab=10000 Ω, r_wiper=75 Ω) → Mcp4xxxMinimal

pot.set_wiper(32)                                              # Set wiper, (code 0-128, channel=0) → None
pot.set_resistance(2200.0)                                     # Set W-B resistance, (ohms, channel=0) → None

while True:
    code = pot.get_wiper()                                     # Read wiper, (channel=0) → int 0-128
    ohms = pot.get_resistance()                                # Read W-B resistance, (channel=0) → float Ω
    print('code=%d  R_WB=%.0f ohm' % (code, ohms))
    time.sleep(1)
```

**C++ (Linux; same driver code on Arduino, Zephyr, ESP-IDF, Pico SDK, STM32Cube)**
```cpp
#include "I2CConnectionLinux.h"
#include "MCP4XXX.h"

int main() {
    I2CConnectionLinux connection(1, 0x58);

    MCP4XXXMinimal pot(connection, MCP4XXXPart::MCP4532, 10000.0f, 75.0f); // Create MCP4XXX driver, (connection, part, r_ab=10000 Ω, r_wiper=75 Ω)
    pot.init();                                              // Bus check, () → void

    pot.set_wiper(32, 0);                                    // Set wiper, (code 0-128, channel=0) → void
    pot.set_resistance(2200.0f, 0);                          // Set W-B resistance, (ohms, channel=0) → void

    while (true) {
        uint16_t code = pot.get_wiper(0);                        // Read wiper, (channel=0) → uint16_t 0-128
        float ohms = pot.get_resistance(0);                      // Read W-B resistance, (channel=0) → float Ω
        printf("code=%d R_WB ohm=%.1f\n", (int)(code), (double)(ohms));
        usleep((1000) * 1000);
    }
}
```

**Node.js**
```js
const { I2CConnection } = require('periph/src/connection/i2c');
const { Mcp4xxxMinimal } = require('periph/src/chips/adc_dac/mcp4xxx');

const I2C_BUS  = parseInt(process.env.I2C_BUS  || '1', 10);
const I2C_ADDR = parseInt(process.env.I2C_ADDR  || '0x58', 16);

const connection = new I2CConnection(I2C_BUS, I2C_ADDR);
const pot = new Mcp4xxxMinimal(connection, 'MCP4532', 10000.0, 75.0);  // Create MCP4XXX driver, (connection, part='MCP4532', rAb=10000 Ω, rWiper=75 Ω) → Mcp4xxxMinimal

(async () => {
    await pot.init();                                       // Bus check, () → void
    await pot.setWiper(32);                                 // Set wiper, (code 0-128, channel=0) → void
    await pot.setResistance(2200.0);                        // Set W-B resistance, (ohms, channel=0) → void

    setInterval(async () => {
        const code = await pot.getWiper();                  // Read wiper, (channel=0) → int 0-128
        const ohms = await pot.getResistance();             // Read W-B resistance, (channel=0) → float Ω
        console.log('code=%d  R_WB=%s ohm', code, ohms.toFixed(0));
    }, 1000);
})();
```

**Rust**
```rust
use linux_embedded_hal::I2cdev;
use periph::chips::adc_dac::{Mcp4xxxMinimal, Mcp4xxxPart};
use std::thread::sleep;
use std::time::Duration;

let dev = I2cdev::new(format!("/dev/i2c-{}", 1)).expect("open i2c bus");
let mut pot = Mcp4xxxMinimal::new(dev, 0x58, Mcp4xxxPart::Mcp4532, 10000.0, 75.0);  // Create MCP4XXX driver, (i2c, addr, part, r_ab 10000 Ω, r_wiper 75 Ω) → Mcp4xxxMinimal

pot.init().unwrap();                                            // Bus check, () → ()
pot.set_wiper(32, 0).unwrap();                                  // Set wiper, (code 0-128, channel) → ()
pot.set_resistance(2200.0, 0).unwrap();                         // Set W-B resistance, (ohms, channel) → ()

loop {
    let code = pot.get_wiper(0).unwrap();                       // Read wiper, (channel) → u16 0-128
    let ohms = pot.get_resistance(0).unwrap();                  // Read W-B resistance, (channel) → f32 Ω
    println!("code={}  R_WB={:.0} ohm", code, ohms);
    sleep(Duration::from_secs(1));
}
```

**Go**
```go
import (
	"github.com/tuhde/Periph/go/periph/connection"
)

conn, err := connection.NewI2CConnection(1, uint8(addr), nil, nil) // Create I2C connection, (bus=1, addr) → (*I2CConnection, error)
if err != nil {
	panic(err)
}
defer conn.Close()

pot, err := adcdac.NewMCP4XXXMinimal(conn, part, 10000, 75) // Create MCP4XXX driver, (connection, part="MCP4532", rAB=10000 Ω, rWiper=75 Ω) → (*MCP4XXXMinimal, error)
if err != nil {
	panic(err)
}
if err := pot.Init(); err != nil { // Bus check, () → error
	panic(err)
}

if err := pot.SetWiper(32, 0); err != nil { // Set wiper, (code 0-128, channel=0) → error
	panic(err)
}
if err := pot.SetResistance(2200, 0); err != nil { // Set W-B resistance, (ohms, channel=0) → error
	panic(err)
}

for {
	code := must(pot.GetWiper(0))      // Read wiper, (channel=0) → (int 0-128, error)
	ohms := must(pot.GetResistance(0)) // Read W-B resistance, (channel=0) → (float64 Ω, error)
	fmt.Printf("code=%d  R_WB=%.0f ohm\n", code, ohms)
	time.Sleep(time.Second)
}
```

**Java (Kotlin and Groovy are analogous)**
```java
import it.uhde.periph.connection.I2CConnection;
import it.uhde.periph.chips.adc_dac.MCP4XXXMinimal;

try (var connection = new I2CConnection(1, 0x58)) {                 // open I²C bus 1, device 0x58, (bus, address) → I2CConnection
    var pot = new MCP4XXXMinimal(connection, "MCP4532", 10000.0, 75.0); // construct driver, (connection, part="MCP4532", rAb=10000 Ω, rWiper=75 Ω) → MCP4XXXMinimal
    pot.init();                                                     // bus check, () → void

    pot.setWiper(32, 0);                                            // set wiper, (code 0-128, channel=0) → void
    pot.setResistance(2200.0, 0);                                   // set W-B resistance, (ohms, channel=0) → void

    for (int i = 0; i < 10; i++) {
        int code = pot.getWiper(0);                                 // read wiper, (channel=0) → int 0-128
        double ohms = pot.getResistance(0);                         // read W-B resistance, (channel=0) → double Ω
        System.out.printf("code=%d  R_WB=%.0f ohm%n", code, ohms);
        Thread.sleep(1000);
    }
}
```

**Node-RED** — node `mcp4xxx` in `node-red-contrib-periph-adc-dac`: place the node on a flow, set the bus and address (or pin) in its config, and inject a message to trigger it. Import `examples/mcp4xxx/demo.json` for a working flow.

## Notes

- Command byte = address << 4 | operation << 2 | D8; reads return two bytes.
- An invalid command (e.g. wiper 1 on a single part, EEPROM addresses on a volatile part, continuous writes to EEPROM) is NACKed and the chip ignores everything until the next START — the driver validates first.
- EEPROM writes start at the STOP and take ≤ 10 ms; poll `STATUS.EEWA` instead of sleeping.
- WiperLock and write protect change only with a high-voltage command (`HVC/A0` at 8.5–12.5 V, external circuit); the library drives an optional control pin.
- TCON is volatile on every part: restore shutdown / terminal state after each power-up.
- The General Call (address `0x00`) is enabled at power-up (`GCEN` = 1).

## Platform support

| Python | C++ | Node.js | Node-RED | Rust | Go | JVM | Sigrok |
|:------:|:---:|:-------:|:--------:|:----:|:--:|:---:|:------:|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
