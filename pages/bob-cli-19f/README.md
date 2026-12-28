# Bead: bob-cli-19f — q does not close Mac Capture's Control-T template shelf, and a recent template can own the key Q

[Bead Pages](../README.md) / bob-cli-19f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-18s.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 10:05:31 EST

## Description

`decisions:q-and-ctrl-bracket-mirror-esc` says that `q` closes every panel Esc closes, and that no row key may claim it. The Control-T template shelf of Bob Mac Capture breaks both halves. Found by bob-cli-18s.1.4 (note 1). It predates that epic.

- `templateShelfCommand` in `CaptureKeyCommandRouter.swift` handles Esc and Ctrl+[, but has no case for `q`.
- `CaptureTemplateShelfKeys.keys` in `CaptureTaskTemplates.swift` still gives a recent template the key Q when the list is long enough. Named templates already refuse `q` in the config.

Route `q` to `.dismissTemplateShelf` and leave Q out of the letters for recent templates. Check the shelf's other lists for the same gap, and update `docs/keyboard.md`.

---

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CaptureKeyCommandRouter.swift templateShelfCommand`

Press Control-T on an empty draft, then q. The shelf stays open.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19f: q does not close Mac Capture's Control-T template shelf, and a recent template can own the key Q [open]"]
```
