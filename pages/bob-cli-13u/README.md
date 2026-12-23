# Bead: bob-cli-13u — Replace the entire closed (( token on a mid-token vault task pick in Mac Capture

[Bead Pages](../README.md) / bob-cli-13u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.land/README.md) · **Size:** medium
**Created:** 2026-12-23 02:51:27 EST

## Description

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CapturePanelModel.swift, presentPicker, pickerQueryEnd and acceptPickerRow`

Place the caret at | in `Plan @sase_bob ((cab|les)) then ship` and pick the vault task ^cables. The phase saw `[[sase_bob#^cables]]les)) then ship`. In 300d4f81 the real draft-link-complete-mid-caret.json has marker 60..<68 with cursor 64. The mounted range stops at 64, and vault insertion uses that range, leaving `ad))` from `((bead))`. Preserve the full Bob marker on vault accepts, including the ID prompt where applicable. Add hosted coverage with trailing prose and ensure unclosed multiword queries keep the caret response range.

The link text is corrupted when finishing an existing token. Keep the fix scoped to vault picks and preserve the working draft splice.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13u: Replace the entire closed (( token on a mid-token vault task pick in Mac Capture [open]"]
```
