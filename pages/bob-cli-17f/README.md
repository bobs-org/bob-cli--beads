# Bead: bob-cli-17f — Remove the update-only TaskTriage lock from SASE's approved-launch admission

[Bead Pages](../README.md) / bob-cli-17f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 04:46:54 EST

## Description

Proposed by `bob-cli-16u.1.3` (note 2), part of the work on `bob-cli-16u`. This is in the sase repository.

Since 51d4d8e8c5 one host-wide lock keeps two approved-launch admission passes apart. `exclude_older_triage` and the loop over older locks in `src/sase/scripts/_approved_launch_lock.py`, with its caller in `_bead_task_triage_reconcile.py`, exist only for the moment of an update: a TaskTriage process from before that commit knows only its own `bead_task_triage.lock`.

athena and apollo have run a release with the commit since 2026-12-26. First confirm that no other host still runs an older scheduler. Then remove the function, the loop, the "TaskTriage from before an update" answer, their tests, and the sentence about it in `docs/reference/work-units/bead-approved-launch.md`. Keep `admission_lock` itself.

---

\## Feature proposal

Delete exclude_older_triage and the older-lock loop from _approved_launch_lock.py once no host runs an older scheduler.

It had to stay for the rollout of bob-cli-16u.1, and can go only when every host has restarted on the new release.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17f: Remove the update-only TaskTriage lock from SASE's approved-launch admission [open]"]
```
