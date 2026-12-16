# Bead: bob-cli-zy — Prose version sheet shows a late Changes since answer after switching to a blocked view

[Bead Pages](../README.md) / bob-cli-zy

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** small
**Created:** 2026-12-16 08:21:02 EST

## Description

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/241tq-plugin-cabinet-snapshot-sheet.js ProseSnapshotVersionModal`

Proposed by bob-cli-z0.15 (note #2), triaged by the bob-cli-z0 land agent. Open a prose version sheet and start Changes since, then switch at once to a synchronously blocked view (for example a first version's Changes in). snapshotRequest is not bumped, so the late in-flight Changes since answer overwrites the status and body. NoteSnapshotVersionModal (241tqb) avoids it by incrementing snapshotRequest at the top of snapshotLoadCurrentView; apply the same to the prose sheet with a unit test.

The sheet can show the wrong view's diff under a quick view switch.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zy: Prose version sheet shows a late Changes since answer after switching to a blocked view [open]"]
```
