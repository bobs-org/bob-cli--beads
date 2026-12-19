# Bead: bob-cli-110 — Update glossary:record-note walk\_by sentence for scalar Area walks and note ROOT slices in glossary:area-card

[Bead Pages](../README.md) / bob-cli-110

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10v.land/README.md) · **Size:** small
**Created:** 2026-12-19 05:21:35 EST

## Description

Proposed by bob-cli-10v.8 (note #1, PROPOSED FOLLOW-UP) and triaged by bob-cli-10v.land. bob-cli-10v's reviewer DECISIONS authorized memory edits only for glossary:root-album, glossary:album-note, decisions:album-choice-field-rules, and decisions:root-albums-hang-from-vault-root, so glossary:record-note and glossary:area-card could not be edited inside the epic.

---

\## Memory update

- **Path:** `glossary/record-note.md (and glossary/area-card.md)`

In sase/memory/glossary/record-note.md, extend the walk_by sentence (which currently says 'with walk_by set, the field's choice groups in outline pre-order') to note that walk_by also accepts a scalar values: area field in AreaGraph outline pre-order, that root albums default to walking by area when walk_by is omitted, and that walk_by: false opts out to title order. Optionally mention in sase/memory/glossary/area-card.md that Area Cards paint render-time ROOT album slices in the Albums cabinet without writing rows to area notes. Then run sase memory init and just docs-gen.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-110: Update glossary:record-note walk_by sentence for scalar Area walks and note ROOT slices in glossary:area-card [open]"]
```
