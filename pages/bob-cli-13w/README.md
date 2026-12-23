# Bead: bob-cli-13w — Keep Mac task locators readable beside long titles in the other capture pickers

[Bead Pages](../README.md) / bob-cli-13w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 02:51:46 EST

## Description

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CapturePickerView.swift, CapturePickerRowView.rowContent and CapturePickerLinkWidth`

Render long identical titles and distinct long IDs at 620 and 760 pt for dependency, relation, task Go To and ^ rows. At 300d4f81 the title has layoutPriority(1) and non-wikilink locatorText has only maxWidth 260. This was the layout that squeezed the (( locator at 620 pt before the width floor. Verify affected rows in renders, then reserve enough width for the locator without stretching short ones or losing badges.

The affected non-wikilink rows were identified by code inspection. The phase rendered the matching failure for (( only. Add a layout regression for the affected pickers.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13w: Keep Mac task locators readable beside long titles in the other capture pickers [open]"]
```
