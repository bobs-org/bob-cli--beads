# Bead: bob-cli-101 — Album Changes since in the version sheet ignores unsaved record and track edits

[Bead Pages](../README.md) / bob-cli-101

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** small
**Created:** 2026-12-16 08:21:29 EST

## Description

\## Bug

- **Location:** `bob-plugins bob-ledger-tools 241tqb NoteSnapshotVersionModal / SnapshotService diff reader (241tnd)`

Proposed by bob-cli-z0.15 (note #5), triaged by the bob-cli-z0 land agent. Edit a record of an album in an open editor without saving, then open the album's version sheet and choose Changes since. bob snapshots diff reads saved files, so the unsaved edit is missing. Single-file subjects pass the buffer through -s stdin. Fix: before an album-family diff, reuse the SnapshotService pre-flush (save every dirty editor on <album>.md or under <album>/).

Changes since can understate drift on an album while records are being edited.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-101: Album Changes since in the version sheet ignores unsaved record and track edits [open]"]
```
