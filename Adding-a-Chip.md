# Adding a Chip

## Overview

```
Step 1: You — open a GitHub issue
    ↓
Steps 2–3: ClaudeCode — process the issue (datasheet + spec)
    ↓
Steps 4–7: OpenCode — process the issue (implementation + tests + PR)
```

---

## Step 1 — Open an issue

Create a GitHub issue with:
- Chip name and manufacturer
- Link to the datasheet (or attach the PDF)
- Category (see the category table in [[Architecture]])

Label the issue `needs-spec`.

---

## Steps 2–3 — ClaudeCode: Process Issue #xx

Tell Claude Code to process the issue. It will:

1. Download and commit the datasheet to `datasheets/<category>/<chipname>.pdf`
2. Read the datasheet and write a complete spec at `specs/<category>/<chipname>.md` using `specs/_template_chip.md`
3. Post a "Ready for implementation" comment on the issue
4. Remove the `needs-spec` label and add `needs-implementation` and all relevant `transport:*` labels

The spec includes the register map, bit fields, initialization sequence, conversion formulas, Minimal and Full API tables, a demo scenario, and the implementation checklist. It is the single source of truth — implementation may not deviate from it.

---

## Steps 4–7 — OpenCode: Process Issue #xx

Tell OpenCode to process the issue. It will find the "Ready for implementation" comment and:

4. Create a feature branch (`feature/<chipname>`)
5. Implement all platforms against the spec (Python, C++, Node.js, Node-RED, Rust) including drivers, examples, and inline documentation
6. Write hardware tests for all platforms
7. Open a PR — one commit per stage (Minimal, then Full), with every box in the spec's `## Implementation Checklist` ticked

---

## Adding a transport (instead of a chip)

The workflow is the same — open an issue, then ClaudeCode processes it (spec only, no datasheet), then OpenCode implements it — with these differences:

- **ClaudeCode** writes the spec at `specs/transport_<name>.md` using `specs/_template_transport.md`; no datasheet is committed
- **OpenCode** implements the transport across all platform layers (not a chip driver); branch is `feature/transport-<name>`

See [[Transports]] for the transport interface contract.
