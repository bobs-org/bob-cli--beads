# Bead: bob-cli-17c — Merging a project's own task into a task copies its #prj tag onto the requirement

[Bead Pages](../README.md) / bob-cli-17c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 19:26:51 EST

## Description

Proposed by bob-cli-16l.1.7 (note #3); reproduced and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it. `bob task merge` already did it; the epic's picker only offers it.

Root cause: `src/native/task_merge/payload.rs` drops only the global `#task` tag from the copied description. Drop the lifecycle tags of a `^prj` line too, for tasks and for the plain bullets of the other destinations, and update the picker's own stripping in bob-plugins (`252b-send-task-preview.js`) if it is no longer needed.

---

\## Bug

- **Location:** `src/native/task_merge/payload.rs`

With `- [ ] #task #prj Mend the fence ^prj` in garden_fence.md, run `bob task merge -o -i garden:beds garden_fence:prj`. garden.md gets `- [ ] #prj Mend the fence`.

A stray lifecycle tag on a requirement, which searches for project tasks then find.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17c: Merging a project's own task into a task copies its #prj tag onto the requirement [open]"]
```
