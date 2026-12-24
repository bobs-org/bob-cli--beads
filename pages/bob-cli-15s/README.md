# Bead: bob-cli-15s — Check disappearing Markdown punctuation in the Mac task diff with Increase Contrast

[Bead Pages](../README.md) / bob-cli-15s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.land/README.md) · **Size:** large
**Created:** 2026-12-24 08:19:11 EST

## Description

Compare the attached standard and increased light appearances and the dark task card from macOS run 51579217889, tree 55bbd97c2997f494348b865aa15802660f823d78. The list dashes beside the requirements and the backticks flanking ssh disappear against the gray card. In the dark long-title example the asterisks flanking zoë nearly disappear on the green insert. The forced SwiftUI _colorSchemeContrast in CaptureLiveTodoHostedTests may differ from a real Mac. First verify with actual Increase Contrast in an isolated app, both appearances, with and without TODO marks. If reproduced, make syntax legible while retaining hierarchy and exact copy text, and add a regression check. If only the harness is affected, correct and verify its appearance setup instead. The cause needs verification.

---

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/BlockDiffCard.swift tokenColor(for:) .syntax and Tests/BobMacCaptureTests/CaptureLiveTodoHostedTests.swift testRenderDraftsWithTheirPreviews`

Compare live-todo-note-minimum-light.png with live-todo-note-minimum-contrast-light.png and inspect live-todo-long-minimum-contrast-dark.png in render-fixtures on run 51579217889. Check dashes, backticks and bold delimiters inside the task diff at 620 pt.

The high contrast renders hide selectable syntax. On-device impact remains unconfirmed.

## References

- file:explicit:ec761dda54d7299f1b600e7b
- file:explicit:4f6476c5655ed1ada1a613bb
- file:explicit:57b1a0dc55f3a1e4037e7784

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15s: Check disappearing Markdown punctuation in the Mac task diff with Increase Contrast [open]"]
```
