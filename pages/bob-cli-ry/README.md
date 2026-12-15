# Bead: bob-cli-ry — Capture pull-forward writes its Schedule entry under the first managed log of any kind, not only a SCHEDULE LOG

[Bead Pages](../README.md) / bob-cli-ry

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-rv.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rv.land/README.md) · **Size:** small
**Created:** 2026-11-28 12:38:07 EST · **Closed:** 2026-12-01 19:50:51 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-rt][1] | Adding REOPEN LOG to ManagedTaskLogKind (rt's fix) would make first_direct_managed_log_start also match it; coordinate the Schedule-only lookup |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rt/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/capture_task_toggle/task_update.rs plan_task_next/plan_task_link via capture::sub_bullet::first_direct_managed_log_start`

Proposed by the epic bob-cli-rv plan (plan:202611/task_log_datetime_stamps.md, "Known pre-existing issues for the land phase to triage"); triaged and re-confirmed on bob-cli master b307eb41 by the bob-cli-rv land agent.

Root cause: both pull-forward planners in `src/native/capture_task_toggle/task_update.rs` (`plan_task_next` ~96 and `plan_task_link` ~200) find the insertion parent with `capture::sub_bullet::first_direct_managed_log_start`. That returns the first direct-child managed log of ANY kind (Schedule, Work, or Rotten; see `parse_managed_task_log_marker`). The `_STAMP · FROM → TODAY_ — 🍅 pulled into today's Pomodoro` entry therefore lands under a `🛠️ **WORK LOG**` or `🥀 **ROTTEN LOG**` when that log comes first, or when the task has no Schedule Log at all. `docs/capture.md` (~7896-7908 and ~2013) promises Schedule Log only: "When the task already owns a direct-child `🗓️ **SCHEDULE LOG**`, Bob prepends a dated entry under it … No Schedule Log is created for a task that does not already have one."

Repro: a Ready task with a future `[scheduled:: 2026-12-05]`, one `🛠️ **WORK LOG**` child, and no Schedule Log. Run `BOB_NOW='2026-11-28 14:32:00' bob capture '@note:id'` (or any Ensure Next / link path that pulls forward). The scheduled field is removed, and a `_2026-11-28 14:32 · 2026-12-05 → 2026-11-28_ — 🍅 …` line is prepended under WORK LOG.

The block-id-prompt twin (`plugins/block-id-prompt/src/040-editor-pomodoro-and-logs.js` `formatScheduleLogEntryLine` / `070` `planTargetTaskUpdate`) mirrors these bytes. Check whether it shares the any-kind lookup, and fix both together.


Pull-forward history lands in the wrong log. A Work Log gains a non-work entry, and a Rotten Log gains an entry that the Rotten parsers and decay tallies may misread. The Schedule Log history the docs promise is missing. Fix: look up only a direct-child `🗓️ **SCHEDULE LOG**` (`ManagedTaskLogKind::Schedule`), skip the entry when there is none, and add tests with Work/Rotten logs ahead of or instead of the Schedule Log.

## Notes

[2026-12-01T23:41:20Z · bob-cli-sq.land] bob-cli-sq landing: ca6cc4f1 (bob-cli-sq.1) added ManagedTaskLogKind::Reopen, so first_direct_managed_log_start now also matches 📬 REOPEN LOG. Both pull-forward planners in task_update.rs therefore also write the pull-forward entry under a Gmail Task's REOPEN LOG. The block-id-prompt twin is already Schedule-only (findScheduleLogMarker in 040-editor-pomodoro-and-logs.js), so only Rust needs the fix. The bob-cli-sq landing tale fixes this bead with a Schedule-only lookup and closes it.

[2026-12-02T00:50:51Z · bob-cli-sq.land] Schedule-only pull-forward lookup: first_direct_schedule_log_start in capture::sub_bullet, used by both plan_task_next and plan_task_link. Writes under a direct-child Schedule Log or nowhere; Work, Rotten, and Reopen logs are skipped. Tests: finds_the_direct_child_schedule_log_only, capture_task_toggle_pull_forward_writes_only_under_schedule_log, plus reopen-only / work-before-schedule / rotten-only covering both planners. Rebased onto origin/master c02481d9. just lint clean; just test red only for the listed pre-existing pomodoro_name_not_configured cases (10 lib + 2 CLI).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ry: Capture pull-forward writes its Schedule entry under the first managed log of any kind, not only a SCHEDULE LOG [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.71.final][1] | Check the related bead grk/cld referenced for managed-log registry work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.71.final/README.md

<!-- sase:referenced-by:end -->
