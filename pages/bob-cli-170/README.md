# Bead: bob-cli-170 — A one-off relation label is not hidden when a merge or move resumes after the New block ID prompt

[Bead Pages](../README.md) / bob-cli-170

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 13:13:23 EST

## Description

Root cause: resumeRelationMergeAfterIds and resumeRelationMoveAfterIds call showRelationLabelStage, which sets relationLabelOneOff to false. The one-off choice is not saved in pending.merge or pending.move, so the commit after the prompt no longer hides the label. Ordinary links carry it in pending.naming since 699a815a. Likely fix: carry the flag the same way for merge and move. Not reproduced in Obsidian.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/429a-relation-merge-commit.js resumeRelationMergeAfterIds, 429b-relation-move-commit.js resumeRelationMoveAfterIds, and 426-picker-relation-stage.js showRelationLabelStage (line 700)`

In the relation label stage choose a label that moves dependents, press Control-D for one-off, and link to a task with no block ID. Enter an ID in the prompt. The link is written, but the label should stay visible in later suggestions.

Low. The link is right; the label is not hidden as asked, and must be hidden by hand.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-170: A one-off relation label is not hidden when a merge or move resumes after the New block ID prompt [open]"]
```
