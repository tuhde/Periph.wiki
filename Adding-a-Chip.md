# Adding a Chip

This page describes the full workflow for adding a new chip driver to Periph. The same workflow is used by both AI agents and human contributors.

## Overview

```
Issue created
    ↓
Datasheet committed → Spec written → Issue labelled "needs-implementation"
    ↓
Implementation on feature branch
    ↓
PR opened and merged
```

---

## Step 1 — Open an issue

Create a GitHub issue with:
- Chip name and manufacturer
- Link to the datasheet (or attach the PDF)
- Category (see the category table in [[Architecture]])

Label the issue `needs-spec`.

---

## Step 2 — Commit the datasheet

Download the datasheet and commit it at:

```
datasheets/<category>/<chipname>.pdf
```

The `datasheets/` tree mirrors `specs/` — same category subdirectory names.

---

## Step 3 — Write the spec

Copy the template and fill it in completely:

```
cp specs/_template_chip.md specs/<category>/<chipname>.md
```

The spec must include:
- Register map with all bit fields
- Initialization sequence and timing
- Data conversion formulas (raw ADC → SI units)
- **Minimal API table** — all methods, all defaults explicit
- **Full API table** — all additional methods
- Demo scenario description
- Implementation checklist

The spec is the single source of truth. Implementation may not deviate from it.

### What belongs in Minimal vs. Full

| Belongs in Minimal | Belongs in Full |
|--------------------|-----------------|
| Constructor with transport + essential parameters | All configuration methods |
| Primary measurement method(s) | Alert / interrupt setup |
| Sensible register defaults baked in | Register-level access |
| Nothing requiring configuration | Additional output modes |

The rule: a user should get a working reading with just `<Chip>Minimal(transport)` and no extra configuration.

---

## Step 4 — Create the feature branch

```bash
git checkout -b feature/<chipname>
```

---

## Step 5 — Implement

Create a feature branch and implement against the spec for all platforms:

| Language | Paths |
|----------|-------|
| Python driver | `python/periph/chips/<category>/<chip>.py` |
| Python examples | `python/examples/<category>/<chip>/minimal.py`, `complete.py`, `demo.py` |
| C++ driver | `cpp/src/chips/<category>/<Chip>.h`, `<Chip>.cpp` |
| C++ examples | `cpp/examples/<Chip>_Minimal/`, `<Chip>_Complete/`, `<Chip>_Demo/` |
| Node.js driver | `nodejs/packages/periph/src/chips/<category>/<chip>.js` |
| Node.js examples | `nodejs/packages/periph/examples/<category>/<chip>/minimal.js`, `complete.js`, `demo.js` |
| Node-RED node | `nodejs/packages/node-red-contrib-periph-<category>/nodes/<chip>/<chip>.js` + `<chip>.html` |
| Node-RED flow | `nodejs/packages/node-red-contrib-periph-<category>/examples/<chip>/demo.json` |
| Rust driver | `rust/periph/src/chips/<category>/<chip>.rs` (add `pub mod` to `mod.rs`) |
| Rust examples | `rust/examples/<chip>_minimal/`, `<chip>_complete/`, `<chip>_demo/` |

See `AGENTS.md` in the repo for detailed per-language code conventions.

---

## Step 6 — Write tests

Add one test file per platform. Use INA226 as the reference implementation. Every test must:

- Print `PASS <label>` or `FAIL <label>[: detail]` per check
- Print `===DONE: N passed, N failed===` as the last line
- Exit non-zero if any check failed (host-side platforms)

| Platform | Path |
|----------|------|
| Arduino | `cpp/tests/<category>/<chip>_test/<chip>_test.ino` |
| Linux GCC | `cpp/tests/<category>/<chip>_test_linux/<chip>_test_linux.cpp` |
| MicroPython | `python/tests/<category>/<chip>_test.py` |
| CircuitPython | `python/tests/<category>/<chip>_test_cp.py` |
| Linux Python | `python/tests/<category>/<chip>_test_linux.py` |
| Node.js | `nodejs/tests/<category>/<chip>_test.js` |
| Zephyr RTOS | `cpp/tests/<category>/<chip>_test_zephyr/src/main.cpp` + CMakeLists.txt + prj.conf |
| Rust Linux | `rust/tests/<category>/<chip>_test/src/main.rs` + Cargo.toml |

---

## Step 7 — Open a PR

- One commit per stage (Minimal, then Full)
- Link the datasheet in the PR description
- CI must pass (compile checks on Arduino, Linux GCC, Python syntax, Node.js syntax)

Tick every box in the spec's `## Implementation Checklist` before opening the PR.

---

## Adding a transport (instead of a chip)

Transport specs live at `specs/transport_<name>.md`. The workflow is the same except:

- No datasheet to commit (well-known protocols use existing specs / knowledge)
- Spec goes at `specs/transport_<name>.md` using `specs/_template_transport.md`
- Branch: `feature/transport-<name>`
- Implementation touches every platform's transport layer, not any chip driver

See [[Transports]] for the transport interface contract.
