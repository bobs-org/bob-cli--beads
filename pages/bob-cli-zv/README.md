# Bead: bob-cli-zv — Name each subject's kept source files in bob snapshots list JSON so the plugin refreshes on embed edits

[Bead Pages](../README.md) / bob-cli-zv

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** medium
**Created:** 2026-12-16 08:20:36 EST

## Description

\## Feature proposal

Proposed by bob-cli-z0.12 (note #2), triaged by the bob-cli-z0 land agent. Add the latest version's source paths (files[].path with role) to each subject in `bob snapshots list -f json` (snapshots_v1, additive). Then have bob-ledger-tools SnapshotService (241tnb) watch those paths, so an edit to a kept embed triggers the debounced refresh instead of waiting for the next focus, keep, or ref trigger.

The shipped refresh triggers meet the plan (subject + album members + focus/keep/ref). Embed watching is an extra contract field across bob-cli and bob-plugins.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zv: Name each subject's kept source files in bob snapshots list JSON so the plugin refreshes on embed edits [open]"]
```
