# Adding a Chip

## Overview

```
Step 1: You — open a GitHub issue
    ↓
Step 2: ClaudeCode — process the issue (datasheet + spec + wiki page)
    ↓
Step 3: OpenCode — process the issue (implementation + tests + PR)
    ↓
Step 4 (optional): OpenCode — reimplement with a different model for comparison
```

---

## Step 1 — Open an issue

Create a GitHub issue with:
- Chip name and manufacturer
- Link to the datasheet (or attach the PDF)
- Category (see the category table in [[Architecture]])

Label the issue `needs-spec`.

---

## Step 2 — ClaudeCode: Process Issue #xx

Tell Claude Code to process the issue. It will:

1. Download and commit the datasheet to `datasheets/<category>/<chipname>.pdf`
2. Read the datasheet and write a complete spec at `specs/<category>/<chipname>.md` using `specs/_template_chip.md`
   - For chips with I²C transport, also add the chip's entry to `registry/chips.json` (addresses, identity register or `null`, probe safety) and regenerate the discovery tables with `node registry/scripts/generate.js` — see [[I2C-Discovery]]
3. Create a wiki page `<ChipName>.md` with key parameters, address table, quick-start snippets, and platform matrix; add it to the sidebar and link it from [[Supported-Chips]] and [[Home]]
4. Post a "Ready for implementation" comment on the issue; remove `needs-spec` and add `needs-implementation` and all relevant `transport:*` labels

The spec includes the register map, bit fields, initialization sequence, conversion formulas, Minimal and Full API tables, a demo scenario, and the implementation checklist. It is the single source of truth — implementation may not deviate from it.

---

## Step 3 — OpenCode: Process Issue #xx

Tell OpenCode to process the issue. It will find the "Ready for implementation" comment and:

1. Create a feature branch (`feature/<chipname>`)
2. Implement all platforms against the spec — Python (MicroPython, CircuitPython, Linux, UIFlow 1 and UIFlow 2 Blockly blocks — see [[UIFlow-1]] and [[UIFlow-2]]), C++ (Arduino, Linux GCC, Zephyr RTOS, ESP-IDF, Raspberry Pi Pico SDK, STM32Cube), Node.js, Node-RED, Rust (Linux, ESP32-S3), Go (Linux, TinyGo), JVM (Java, Kotlin, Groovy), and the sigrok protocol decoder — including drivers, examples, and inline documentation
3. Write hardware tests for all platforms (Arduino, Linux GCC, Zephyr, ESP-IDF, Pico SDK, STM32Cube, MicroPython, CircuitPython, Linux Python, Node.js, Rust Linux, Rust ESP32-S3, Go Linux, Go TinyGo, JVM); commit the sigrok `.sr` capture file
4. Open a PR — one commit per stage per platform, with every box in the spec's `## Implementation Checklist` ticked

---

## Step 4 (optional) — OpenCode: Reimplement with a different model

Run a second OpenCode session against the same spec using a different model to produce an independent implementation on a separate branch. Useful for comparing output quality, completeness, or documentation style across models.

Tell OpenCode to process the same issue on a new branch (e.g. `feature/<chipname>-alt`) and open a separate PR. Review the two PRs side by side.

---

## Adding a transport (instead of a chip)

The workflow is the same — open an issue, then ClaudeCode processes it (spec only, no datasheet), then OpenCode implements it — with these differences:

- **ClaudeCode** writes the spec at `specs/transport_<name>.md` using `specs/_template_transport.md`; no datasheet is committed
- **OpenCode** implements the transport across all platform layers (not a chip driver); branch is `feature/transport-<name>`

See [[Connections]] for the connection interface contract.
