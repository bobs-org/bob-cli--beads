# Bead: bob-cli-13v — Preserve native Undo for Mac vault (( picks that include cursor\_after

[Bead Pages](../README.md) / bob-cli-13v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 02:51:37 EST

## Description

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CapturePanelModel.swift, acceptPickerRow and setPlainDraft`

On 300d4f81 use the hosted CaptureDraftLinkHostedTests editor and draft-link-complete-pick.json. Pick the existing ^cables row at the end of the bare (( marker (cursor_after 89), then press Command-Z once. The non-nil cursor skips applyBlockIDSpliceNatively and calls setPlainDraft, whose editor.replacePlainText assigns attributedDraft without registering a native edit. This branch predates the epic (f4ed5bbc). Confirm with a window-hosted undo test before fixing, preserving Bob’s caret and submit behavior.

Code-path finding, no live UI reproduction by the reporter. Check that Undo restores exactly the prior draft instead of skipping this pick or reverting earlier typing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13v: Preserve native Undo for Mac vault (( picks that include cursor_after [open]"]
```
