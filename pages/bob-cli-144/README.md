# Bead: bob-cli-144 — Mac email-close card ignores Y and q while Caps Lock is on

[Bead Pages](../README.md) / bob-cli-144

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.land/README.md) · **Size:** small
**Created:** 2026-12-23 04:18:58 EST

## Description

Proposed by `bob-cli-13p.9` (note #2), confirmed by reading the code, not reproduced on the Mac.

With Caps Lock on, the email-close card in Bob Mac Capture ignores `Y` and `q`. Escape and the
buttons still work.

Root cause: `mailCloseCommand` in `Sources/BobMacCapture/CaptureKeyCommandRouter.swift` tests
`modifiers.subtracting(.shift).isEmpty`, and Caps Lock leaves `.capsLock` in that set. The newer
`agentTodoCommand` in the same file removes `.capsLock` first. Check the other cards in the
router for the same test.

---

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CaptureKeyCommandRouter.swift (mailCloseCommand)`

Turn Caps Lock on, submit a capture that closes a Gmail Task, then press Y or q on the card. Nothing happens.

The card looks frozen to the keyboard; only Escape and the buttons work.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-144: Mac email-close card ignores Y and q while Caps Lock is on [open]"]
```
