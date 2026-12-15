# Bead: bob-cli-xi — Mac Shift-Return should start the first bullet under a lone notebook header

[Bead Pages](../README.md) / bob-cli-xi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:15:44 EST

## Description

Proposed by bob-cli-x9.4 (PROPOSED FOLLOW-UP note #3), triaged by the bob-cli-x9 land agent. Repo: bob-mac-capture (linked).

`CaptureListHeaderNewline.startsFirstBullet` (`Sources/CaptureCore/CaptureList.swift`) accepts an item that needs `list_item` or has mode `note_pull`. bob-cli a3a3be09 made a lone notebook header report the `notebook_note` need, so the same gesture can now recognize it.

**Fix.** Also accept the `notebook_note` need when the item is the header line alone. Keep a plain newline when the notebook route sits at the end of a typed item. Add cases to `Tests/CaptureCoreTests/CaptureListTests.swift`, update `docs/capture-lists.md`, and gate on the exact-SHA macOS CI run.

---

\## Feature proposal

Shift-Return at the end of a lone `@notebook` header should insert "
- " and start the first note bullet, as it already does under a lone `@area` header.


Epic bob-cli-x9 fixed the false error for that header and had no keyboard behavior in scope. Today the key inserts a bare newline, which is a missing convenience and not a fault the epic introduced.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xi: Mac Shift-Return should start the first bullet under a lone notebook header [ready]"]
```
