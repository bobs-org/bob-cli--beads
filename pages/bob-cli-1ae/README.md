# Bead: bob-cli-1ae — %sase:auto: send a task to the machine with the most room

[Bead Pages](../README.md) / bob-cli-1ae

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 10:46:29 EST

## Description

Named under "Afterwards" in `plan:202612/machine_capacity_glance.md`, which left automatic routing out of epic `bob-cli-19n.1`.

Today a task goes to the machine it names, or to `agents.writer`. With `%sase:auto`, Bob would send it to the machine with the most room, using the numbers it already has from `bob agents capacity`.

Questions to settle first:

- When is the machine chosen: when the task is captured, or when it is dispatched?
- What happens when no machine has room, or when a reading is stale?
- Does the choice get written into the task, so that one machine still owns it?

This would change two decisions. `decisions:machine-owns-agent-request` says that work never moves by itself, and `decisions:capacity-glance-shows-room` says that room never decides. Drop this task if Bryan prefers to choose.

---

\## Feature proposal

Let a task say %sase:auto and have Bob pick the machine with the most free room from the readings it already keeps.

Epic bob-cli-19n.1 only informs. Automatic routing is listed in its plan under Afterwards and needs its own decision.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1ae: %sase:auto: send a task to the machine with the most room [open]"]
```
