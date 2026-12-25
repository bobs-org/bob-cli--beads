# Bead: bob-cli-16z — Renaming a relation label from the Mac card leaves the old label in a multi-task draft

[Bead Pages](../README.md) / bob-cli-16z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 13:13:07 EST

## Description

Root cause: finishRelationLabelRename parses the draft again and passes only parse.relations to relationLabelRenameDraftFixUp. For a draft with several tasks, bob puts relations under items[].relations and omits the top-level key, as Tests/Fixtures/relation-describe-parse-list.json shows. The fix-up then has no markers and changes nothing. Likely fix: collect markers from every item as well, with a hosted test on that fixture. Not reproduced in the app.

---

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CapturePanelModel.swift finishRelationLabelRename (line 22524 at a9de7354) and relationLabelRenameDraftFixUp`

Type a two-task draft whose second task has a labelled relation, open its label card, press Control-R, and rename the label. The vault is renamed, but the draft should still show the old label, with no notice, because the parse itself succeeded.

Capturing that draft uses the old label again. Since 787df3594 bob refuses it as a new label with no description, because the rename moved the description to the new name.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16z: Renaming a relation label from the Mac card leaves the old label in a multi-task draft [open]"]
```
