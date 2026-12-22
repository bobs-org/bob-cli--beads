# Bead: bob-cli-13c — sase-bob says a moved task is queued for the next ticks when Launch drops it

[Bead Pages](../README.md) / bob-cli-13c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-122.land--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.land.md) · **Size:** small
**Created:** 2026-12-22 13:37:15 EST

## Description

In `sase-bob`, tapping Launch on a gate whose task has since moved to another machine drops the request, as it should, but the answer says "launched 0; queued 1 for the next ticks". Nothing is queued and nothing will launch.

Root cause: in `src/bob_sase/launch_gate.py`, `launch()` returns `deferred` when its recheck drops the moved request through `_hold` and `_drop_moved`. `_approve` then counts every `deferred` as `queued`, and `_approve_outcome` prints it.

Fix: give a dropped request its own result, and have `_approve_outcome` say it was dropped with the moved reason, for example "nothing launched: bob-cli-1 moved to apollo · add #agent to run there". Extend `test_a_launch_answer_on_a_moved_task_launches_nothing` in `tests/test_launch_gate.py` to check the returned `GateOutcome`. A batch gate with one moved member and one launched member needs a case too.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/launch_gate.py: _approve and _approve_outcome`

In tests/test_launch_gate.py's Harness: set h.vault.machines = ("athena", "apollo"), call h.gated("Water the plants"), set h.task().machine = "apollo", then print h.answer("launch"). It returns status ok, detail 'launched 0; queued 1 for the next ticks', while the request is dropped.

Whoever taps Launch expects a run on this machine that never comes. No task is lost or run twice.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13c: sase-bob says a moved task is queued for the next ticks when Launch drops it [open]"]
```
