# Bead: bob-cli-13y — Use the known new project path when a move shares a nested note’s basename

[Bead Pages](../README.md) / bob-cli-13y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 02:58:00 EST

## Description

\## Bug

- **Location:** `src/native/capture/project_note.rs MoveRequest near apply_batch_move, src/native/task_move/plan.rs resolve_note`

In a scratch vault with home.md and old/home_trip.md, dry-run `Call bank @home^call`, a blank line, `Trip @home^trip@`, and then `- ^call` on the next line. At 1870c8747 the move reports that home_trip is ambiguous between home_trip.md and old/home_trip.md. Removing the move bullet works. The project passes a bare destination_route into the generic move resolver, which looks up basenames unless given an explicit path such as home_trip.md. Pass the staged project's exact destination and preserve ambiguity refusal on genuinely ambiguous user queries.

A sibling basename elsewhere in the vault prevents moving a task into a freshly created project. Add a regression verifying the nested file stays intact.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13y: Use the known new project path when a move shares a nested note’s basename [open]"]
```
