# Bead: bob-cli-19d — bob-plugins agent-mark viewport timing test sometimes misses its keystroke budget

[Bead Pages](../README.md) / bob-cli-19d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-18w.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.land/README.md) · **Size:** large
**Created:** 2026-12-28 00:40:14 EST

## Description

Proposed by `bob-cli-18w.1.9` (note #5) and `bob-cli-18w.1.12` (note #5), triaged by the
`bob-cli-18w.1` land agent. Neither phase changed the code this test times.

The cause is not known. Compare with `bob-cli-176` and `bob-cli-w5`, which track other
timing limits in the same suite.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-task-link-agent-marks-performance.cjs::line-88-keystroke-rebuild`
- **Repro:** `npm test (bob-plugins, athena under load)`

Two full runs passed and two failed, with keystroke rebuilds of 25.8 ms and 30.4 ms. It passed alone every time, on the phase trees and on clean b4bc37c6 and caef84ee.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19d: bob-plugins agent-mark viewport timing test sometimes misses its keystroke budget [open]"]
```
