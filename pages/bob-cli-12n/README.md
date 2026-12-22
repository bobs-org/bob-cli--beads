# Bead: bob-cli-12n — Mac Capture editor never clears underlines painted with a bare .single

[Bead Pages](../README.md) / bob-cli-12n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.land/README.md) · **Size:** small
**Created:** 2026-12-22 06:29:43 EST

## Description

In the Mac Capture editor, an underline painted with a bare `.single` is never cleared.
On an `AttributedString` it lands in SwiftUI's underline key.
`clearEditorHighlightAttributes` resets only AppKit's key, with
`NSUnderlineStyle([])`. Text that stops being a link may therefore stay underlined.

Two places in `CapturePanelModel.paintHighlighting` are affected, by the report of
bob-cli-11x.7:

- link spans, `if category.isUnderlined { … .underlineStyle = .single }` (line 30445 at
  bob-mac-capture 64eb0e17)
- template diagnostics, painted a little further down in the same function

The endpoint underline that bob-cli-11x.7 added names `NSUnderlineStyle.single` and
clears correctly, so it shows the fix: name the AppKit type at both places, or clear
both keys. Tests that read the SwiftUI key need to change with it.

Proposed by bob-cli-11x.7 (note #8), which confirmed the two keys on the Mac with a
small Swift program. Triaged by the bob-cli-11x land agent, who read the code but did
not reproduce it on a Mac.

---

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CapturePanelModel.swift (paintHighlighting, clearEditorHighlightAttributes)`

On a Mac, set AttributedString.underlineStyle = .single on a range, then NSUnderlineStyle([]): the SwiftUI underline key keeps its value.

Text that stops being a link, or a fixed template error, may stay underlined in the editor.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12n: Mac Capture editor never clears underlines painted with a bare .single [open]"]
```
