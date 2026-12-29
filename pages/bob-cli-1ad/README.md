# Bead: bob-cli-1ad — Show why a machine with free room still cannot start work: full disk or paused dispatch

[Bead Pages](../README.md) / bob-cli-1ad

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 10:46:15 EST

## Description

Named under "Afterwards" in `plan:202612/machine_capacity_glance.md`. Bryan chose not to build the disk part inside epic `bob-cli-19n.1` (`warnings_now = no`), and the plan says to file what is still wanted.

A machine can show free room and still be unable to start work. Two known cases:

- **The disk is too full.** Below `workspace.repo_clone_min_free_bytes` SASE refuses to clone. This happened on apollo on 28 and 29 December, during this epic's own work.
- **Bob dispatch is paused** on that machine, so a task sent there waits.

The format is ready. SASE's capacity file, the gateway route and `bob agents capacity` already carry a `warnings` list of `{code, message}`, which is always empty today. The plan's idea was that SASE adds a `low_disk` warning and bob shows its message as the row's `note`, so no app changes. Settle first who knows that dispatch is paused, because that is Bob's state and not SASE's.

Read `decisions:capacity-glance-shows-room` and `decisions:bob-reads-capacity-from-the-gateway` first. A warning informs and never blocks a launch.

---

\## Feature proposal

Fill the warnings list that capacity readings already carry, for a disk below SASE's clone floor and for paused Bob dispatch, and show it as the machine's note.

Bryan answered warnings_now = no for epic bob-cli-19n.1, and the plan lists it under Afterwards.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1ad: Show why a machine with free room still cannot start work: full disk or paused dispatch [open]"]
```
