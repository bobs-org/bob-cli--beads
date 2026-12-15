# Bead: bob-cli-yg — Sized Pomodoro closes stamp the Work Log at the session end, not the write instant

[Bead Pages](../README.md) / bob-cli-yg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md) · **Size:** small
**Created:** 2026-12-15 08:42:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y6.10.1][1] | The epic that stamps closed_at with the draft minute, which exposed the Work Log stamp mismatch |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y6/bob-cli-y6.10.1.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y6.10.1.2 (note #1), triaged by the bob-cli-y6.10.1 land agent.

A sized Pomodoro close stamps its Work Log entry at the sized session end, not the write instant. Example: a 19:15 session closed at 19:42 with `2x!1` plus a `- 1 fixed it` note writes `*2026-12-14 19:25* — fixed it`, while the completed task (since bob-cli-y6.10.1, commit 4d965c3f) gets `[closed_at:: 2026-12-14T19:42]`, the draft minute.

Root cause: `src/native/capture_pomodoro_close/linked_tasks.rs::plan_pomodoro_close_for_entry` forwards its `now` as both the ledger close time and `work_log_at` to `plan_pomodoro_close_for_entry_at`; the sized capture sites in `src/native/capture/pomodoro_close.rs` pass the sized session end as that `now`. The past-recording path (`capture/pomodoro_past.rs`) already passes the write time separately.

decisions:task-log-entries-are-stamped-at-write says every Work Log entry leads with its write instant and one gesture uses one stamp. Fix sketch: thread the draft `now` as `work_log_at` for sized closes (keep the sized end as the ledger close time), update tests that pin sized-close Work Log bytes and docs/capture.md byte examples, and bench capture per decisions:capture-keystrokes-have-latency-budgets.

---

\## Bug

- **Location:** `src/native/capture_pomodoro_close/linked_tasks.rs::plan_pomodoro_close_for_entry (work_log_at = sized end)`

BOB_NOW='2026-12-14 19:42:10' capture '2x!1' plus '- 1 fixed it' on a 19:15 session: the Work Log reads '*2026-12-14 19:25* — fixed it' while the task gets [closed_at:: 2026-12-14T19:42]

The Work Log minute and the task's closed_at disagree for the same gesture; recall and review show the wrong write time.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yg: Sized Pomodoro closes stamp the Work Log at the session end, not the write instant [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.10.1.land][1] | Check whether the related link and status update landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md

<!-- sase:referenced-by:end -->
