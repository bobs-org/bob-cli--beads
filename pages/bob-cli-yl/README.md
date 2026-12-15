# Bead: bob-cli-yl — Cancelling a Done task keeps its stale \[completion::\] beside \[cancelled::\] in Rust and JS close writers

[Bead Pages](../README.md) / bob-cli-yl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** medium
**Created:** 2026-12-15 09:05:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-yk][1] | Same JS close-field twin (taskCloseSet) and fixture; the two fixes should update the twin copies and vectors together |
| related | [bead:bob-cli-yu][2] | A Cancel-clears-completion decision changes the per-family expectations the shared close fixture must encode |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yk/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yu/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y6.3 (PROPOSED FOLLOW-UP note #2), triaged by the bob-cli-y6 land agent. Pre-existing; not caused by bob-cli-y6.

---

\## Bug

- **Location:** `src/native/task_close_fields.rs set_close (Cancelled); bob-plugins task-status-cycler src/022-task-close-fields-twin.js taskCloseSet '-'`

Close a Done task as Cancelled through the cycler's local fallback (counted ranges, or when the Tasks command does not apply). In bob-plugins master 1b03da71:

    c.taskCloseSet("- [x] #task Done [completion:: 2026-12-14]","-","2026-12-15",null)
    → "- [x] #task Done [completion:: 2026-12-14]  [cancelled:: 2026-12-15]"

The dispatcher then flips the mark to `[-]`, so the line carries a stale `[completion::]` beside `[cancelled::]` (and a double space). Rust has the same shape: `src/native/task_close_fields.rs::set_close` for `CloseStatus::Cancelled` only calls `upsert_cancelled_field`, never strips `[completion::]`. Pinned as-is in the bob-plugins task_close_fields vectors ("Both fields" case). Predates bob-cli-y6.

Decide whether a Cancelled close clears a stale `[completion::]` (and the reverse for Done over `[cancelled::]`, which the JS re-append already removes but Rust keeps), then change Rust `set_close`, the JS twin (cycler 022 / nav 016), and both fixtures together.


A cancelled line still reports a completion date to Dataview/Tasks queries and readers.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yl: Cancelling a Done task keeps its stale [completion::] beside [cancelled::] in Rust and JS close writers [ready]"]
```
