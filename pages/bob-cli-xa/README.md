# Bead: bob-cli-xa — Canceling a task directly deletes authored notes under its Pomodoro link

[Bead Pages](../README.md) / bob-cli-xa

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** medium
**Created:** 2026-12-12 20:14:54 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-xb][1] | Same file (task_cancel/prune.rs) and shared vectors; fix together or one after the other |
| related | [bead:bob-cli-xc][2] | Both decide what counts as an authored note under a task link |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xb/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xc/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-x9.2 (PROPOSED FOLLOW-UP note #1), triaged by the bob-cli-x9 land agent.

`bob task reconcile` now keeps authored notes under a canceled task's Pomodoro link (bob-cli-v8, commit c137627b). Canceling directly still deletes them, so the two paths disagree about the same bullet.

**Root cause.** `prune_daily` (`src/native/task_cancel/prune.rs`) removes a dedicated link bullet with its whole subtree. Its callers are `src/native/task_cancel/mod.rs` (Task Card cancel, cancel labels) and `src/native/project_cancel/cascade.rs` (project cancel). The bob-plugins deferral prune does the same. `decisions:consumption-keeps-notes-and-recorded-time` rejects this kind of cleanup.

**Scope choice already made once.** The reviewer answered `direct_cancel_notes = no` for epic bob-cli-x9, so that epic left this alone on purpose and only documented the difference in `docs/projects.md` and `docs/task-status-hooks.md`. Triage decides whether to do it now.

**Fix.** Give the two cancel callers the keep-notes rule reconcile uses: surviving child list items keep the bullet, and the link becomes the task's plain text. Leave `src/native/task_merge/plan.rs` alone. Add keep-notes cases to `tests/fixtures/task_cancel/vectors.json`, copy it byte for byte to bob-plugins, and pass `keepNotes` there from the cancel call sites. Decide separately whether deferral should also keep notes. Update both docs pages.

---

\## Bug

- **Location:** `src/native/task_cancel/prune.rs prune_daily
`

Reproduced by the land agent at e697024a in a scratch vault with `relations.cancel_labels: [duplicate of]`. The day file had `- [ ] Later` / `  - [[tasks#^alpha]]` / `    - my authored note`. After `bob task relate -o -l "duplicate of" -t tasks:gamma tasks:alpha`, the link bullet and "my authored note" were both gone. `bob task reconcile` on the same shape keeps the note.


Canceling a task silently drops notes the user wrote under its Pomodoro link in an open Pomodoro.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xa: Canceling a task directly deletes authored notes under its Pomodoro link [ready]"]
```
