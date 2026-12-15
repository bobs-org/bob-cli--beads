# Bead: bob-cli-2l — Completed-reference relocation duplicates a Task Link already present in the destination completed Pomodoro

[Bead Pages](../README.md) / bob-cli-2l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.p.cld` · **Size:** large
**Created:** 2026-09-29 14:51:35 EDT · **Closed:** 2026-10-24 09:28:48 EDT

## Description

\## Bug

- **Location:** `Completed-reference retirement/relocation: task-status-cycler Ctrl+Enter closed-reference retirement (bob-plugins) and its parity contract in bob task-status-hooks (src/native/task_status_hooks, docs/task-status-hooks.md 'Pomodoro Marker' relocation rules)`

Observed in the Bob vault's `2026/20260929.md` (vault git history):

1. Before: the completed `- [x] (**1350-1425** [t:: 35m]) — GTD` Pomodoro had child
   `🍅 [[bob#^pomodoro-ledger-daily-roadmap]]`, and the later open placeholder
   `- [ ] () — GTD` had child `[[bob#^pomodoro-ledger-daily-roadmap]]` (carried by the close).
2. At vault commit `8e502f3d` (2026-09-29 14:31:36 -0400, files: `bob.md` + the daily note)
   the task `^pomodoro-ledger-daily-roadmap` in `bob.md` was completed (`[x]`). This timestamp
   does not match the 15-minute `bob task-status-hooks` cron (:10/:25/:40/:55), so the writer
   was most likely the Obsidian Ctrl+Enter completion path (task-status-cycler's closed-reference
   retirement), though that is not confirmed.
3. Result in the same commit: the open placeholder's link was removed and the completed GTD
   Pomodoro now contained BOTH `~~[[bob#^pomodoro-ledger-daily-roadmap]]~~` and
   `🍅 ~~[[bob#^pomodoro-ledger-daily-roadmap]]~~`, i.e. the retired link was relocated into the
   last completed Pomodoro (the completed-fallback destination) even though that Pomodoro already
   held a link to the same task. The relocated copy also lacks the 🍅 marker that
   docs/task-status-hooks.md says a live non-transcluded link moved to the completed fallback
   should get.
4. At `0427125a` (18 s later) the user hand-deleted the unmarked duplicate.

Reproduce with `git -C ~/bob show 8e502f3d -- 2026/20260929.md`. To reproduce fresh: put
the same task link under a completed Pomodoro and under a later open untimed placeholder
(no open timed Pomodoro), then complete the task with Ctrl+Enter in Obsidian (and separately run
`bob task-status-hooks --dry-run`). Check whether the completed Pomodoro ends up with two
struck links to the same task.


Minor but recurring ledger noise: every task completed while its link sits both in a finished session and in a carried placeholder can leave a duplicate (and unmarked) struck line in the completed session, which the user cleans up by hand; duplicate records also skew any per-session link counts.

## Notes

[2026-10-05T22:06:15Z · bob-cli-4i.land] Proposed by bob-cli-4i.1 (note #1): the Rust half now exists. task_status_hooks::structure::plan_structural_changes takes an opt-in dedupe_into_destination flag (commit 7c8d854). The scoped capture-side retirement (task_complete::retire_completed_links, used by bob capture '!note:block-id') passes true; reconcile (task_status_hooks/sync.rs) still passes false and is byte-identical. What remains for this bead: pass true from reconcile and fix the bob-plugins task-status-cycler JS relocation.

[2026-10-05T23:42:12Z · bob-cli-4i.7.land] Rechecked during bob-cli-4i.7 landing on db1da70: retirement still passes true to plan_structural_changes and reconcile in task_status_hooks/sync.rs still passes false. Parent phase bob-cli-4i.1 #1 is already routed here by bob-cli-4i land note #1; no duplicate or additional completion-epic work.

[2026-10-24T13:28:48Z · bob-cli-an.6.6.6.5.land] Verified by lander bob-cli-an.6.6.6.5 (2026-10-24). ae025fd0 makes reconcile (task_status_hooks/sync.rs plan_structural_changes) pass dedupe_into_destination=true, matching capture retirement; docs/task-status-hooks.md updated. Isolated repro with the fresh build: completed '— GTD' already holding '🍅 [[bob#^roadmap]]', a later open untimed '() — GTD' carrying the same link, no open timed entry, task [x]. bob task reconcile leaves exactly '🍅 ~~[[bob#^roadmap]]~~' (moved_completed_references empty, empty placeholder removed). With the flag flipped back to false the same repro yields two struck links, so the change is causal. The phase's Rust regression exercised only capture retirement (already dedupe=true), so the lander added CLI regression tests/cli/task_status_hooks/structure.rs::task_status_hooks_drops_carried_link_already_in_completed_fallback; it fails with the flag reverted and passes on the fix. bob-plugins 0dbd767 adds a cycler regression showing retireClosedTaskReferencesInText never moves or inserts plain daily links and the in-place strike is idempotent, so reconcile and Ctrl+Enter agree. node --test on scripts/test-task-status-cycler-reference-lifecycle.cjs: 24/24 pass. No plugin deploy needed (test-only change).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-2l: Completed-reference relocation duplicates a Task Link already present in the destination completed Pomodoro [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.4][1] | Need task 2l details for completed-link-dedupe phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.land][2] | Lander bob-cli-an.6.6.6.5 checking current status before close | 2 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.31.cld][4] | Survey ready beads to assess loopable unattended work for a token-budget research report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.cld/README.md

<!-- sase:referenced-by:end -->
