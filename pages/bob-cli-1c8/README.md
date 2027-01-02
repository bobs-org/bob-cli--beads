# Bead: bob-cli-1c8 — Merge a late server edit into the moved copy of a parked task

[Bead Pages](../README.md) / bob-cli-1c8

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.land/README.md) · **Size:** large
**Created:** 2027-01-02 01:46:29 EST

## Description

Proposed by bob-cli-1bq.1.14 (note 1). Vault sync merges each note alone. When a server edits a task in sase.md after the Mac has moved it to sase_ideas.md, the edited copy comes back to sase.md next to the moved one. Nothing is lost: bob conflicts has an open item and bob ideas check says in_both_notes. Pinned by tests/cli/ideas_drill.rs, described in docs/idea-notes.md and the guide, and named as a reopening reason in decisions:idea-notes-share-one-home.

---

\## Feature proposal

When a sync finds a task with the same block ID in the other note of an idea-note pair, apply the edit to that copy and leave no second one. Keep the open conflict when the two edits overlap.

The epic accepted this limit and documents the steps by hand. The change belongs in the block merge of vault sync, which has its own rules (decisions:sync-merges-task-blocks).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c8: Merge a late server edit into the moved copy of a parked task [open]"]
```
