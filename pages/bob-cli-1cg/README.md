# Bead: bob-cli-1cg — sase-bob holds a requested redo without saying why when its first check fails

[Bead Pages](../README.md) / bob-cli-1cg

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.1.land--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.1.land.md) · **Size:** medium
**Created:** 2027-01-02 11:19:19 EST

## Description

In the Agent Card, **Request changes** says "Changes requested." Then sase-bob can hold the
redo on every tick without saying so anywhere.

The first check of a new redo is `_redo_check` in `src/bob_sase/reactions.py`. When it
returns a reason, `Reactor._redo` only adds one to the tick's `held` count and returns. The
reason is dropped: no ledger row, no `⚠️ AGENT:` row, nothing on the agent note, and nothing
in `sase bob dispatch status`. A redo that was already reserved does better, because
`_hold_redo` stores its reason.

Every reason is affected, for example `moved to apollo · add #agent to run there`,
`destination changed`, `store visibility unknown`, `dispatch paused` and `task changed`.

Found while landing bob-cli-1by.1, which looked at one case: a task whose block says
`sase @auto` (bob-cli-1by.1.4 note 1). That epic makes `bob agents redo` refuse that case at
once. The general gap is older: sase-bob b77e738 and 35c3eca, 2026-12-17.

One thing to settle first is where the reason goes. A machine that does not own the task
cannot write a row on it (`wrong_machine`), and `moved to ...` is exactly that case. The
agent note of the run is pinned to the machine that ran it, so that machine can write there.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/reactions.py, Reactor._redo`

`test_a_redo_on_a_moved_task_starts_nothing` in `tests/test_reactions.py` shows it: after
`_prepare_redo(h)`, set the task's machine to `apollo` and run `h.react()`. The result is
`{"held": 1}`, no new generation exists, and no write reached the note. Each later tick
repeats that.


A requested redo waits for ever, and the Agent Card says only that it has not started yet.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1cg: sase-bob holds a requested redo without saying why when its first check fails [open]"]
```
