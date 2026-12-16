# Bead: bob-cli-zm — Scope bob snapshots show VERSION completion to the NOTE already on the line

[Bead Pages](../README.md) / bob-cli-zm

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** medium
**Created:** 2026-12-16 08:19:18 EST

## Description

\## Feature proposal

Proposed by bob-cli-z0.6 (note #5), triaged by the bob-cli-z0 land agent. `bob snapshots show NOTE VERSION` (and diff FROM/TO) complete VERSION through Kind::SnapshotVersion, which lists latest plus every version id/ordinal vault-wide (history::all). Teach the completion engine to pass the earlier NOTE slot to a kind's provider, so VERSION offers only that subject's vN, latest, and stable ids.

Completion has no prior-slot context today, so this changes the shared completion tree/kinds infrastructure rather than the snapshots feature itself.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zm: Scope bob snapshots show VERSION completion to the NOTE already on the line [open]"]
```
