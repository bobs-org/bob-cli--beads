# Bead: bob-cli-155 — The Property Card also mounts inside an open table cell in an area note

[Bead Pages](../README.md) / bob-cli-155

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 13:46:26 EST

## Description

Proposed by bob-cli-13q.1.7 (note 2), triaged by the bob-cli-13q.1 land agent. Root cause: Obsidian opens a nested editor for a table cell, and bob-ledger-tools takes it for the editor of the note. Comparing state.field(editorEditorField) with the cm of the tab editor tells the two apart. bob-conflicts already does this in plugins/bob-conflicts/src/105-marks.js, and bob-ledger-tools does not use editorEditorField anywhere.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/240d-plugin-property-card-host-editor.js and the card mounts that use it`

In Live Preview, open an area note that has a Property Card and a table, then click a table cell. A second card is drawn inside the cell. Seen in a real Obsidian by bob-cli-13q.1.7; not reproduced again by the land agent.

The cell is hard to edit while the card is drawn in it. No data is lost.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-155: The Property Card also mounts inside an open table cell in an area note [open]"]
```
