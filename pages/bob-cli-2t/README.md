# Bead: bob-cli-2t — Close summary entry\_line is empty when Work Log inserts shift the Pomodoros section

[Bead Pages](../README.md) / bob-cli-2t

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-2r.land` · **Size:** small
**Created:** 2026-09-30 10:37:10 EDT · **Closed:** 2026-10-25 07:41:04 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-2r][1] | close-summary entry_line defect found by bob-cli-2r and left outside that epic |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-2r/README.md

<!-- sase:links:end -->

## Description

`build_close_summary_json` sets `entry_line` by indexing `ledger.contents` at `running.line`. `plan_pomodoro_close` then replaces `ledger.contents` with the staged day file after `write_logs` inserts Work Log lines above `## Pomodoros`, while `running.line` stays the pre-image index. `plan_pomodoro_close_item` copies that string into the top-level `task_line`.

The index no longer names the closed headline. It often lands on a blank line, so both fields are empty. `locate_close_headline` already refuses an empty `entry_line` and finds the rewritten headline for `pomodoro_blocks`. The close card and any consumer of `entry_line` / `task_line` still see the blank.

This predates epic bob-cli-2r. The staged overwrite is in `plan_pomodoro_close` from the 2026-09-29 close split (`f8b03c2`). The epic's plan pins `pomodoro_close` item JSON byte for byte and only required block-ref indices to survive the shift. Test `capture_pomodoro_close_tracks_blocks_past_day_file_work_log` covers that layout for blocks and does not assert `entry_line`.

---

\## Bug

- **Location:** `src/native/capture/pomodoro_close.rs build_close_summary_json entry_line; task_line copy in plan_pomodoro_close_item`

Use the day file from `tests/cli/capture/pomodoro_close.rs` `capture_pomodoro_close_tracks_blocks_past_day_file_work_log`: a `^build` task above `## Pomodoros`, running CAPTURE `0920-0950`, `BOB_NOW=2026-09-28 09:37:00`, capture `=x`.

Read `json["pomodoro_close"]["entry_line"]` and `json["task_line"]`. Both come from `ledger.contents.lines().nth(running.line - 1)` after the staged day file has been shifted by the Work Log insert (`src/native/capture/pomodoro_close.rs` around the `entry_line` assignment, and `task_line: summary.entry_line.clone()` in `plan_pomodoro_close_item`). `src/native/capture_pomodoro_close/linked_tasks.rs` `plan_pomodoro_close` assigns `ledger.contents = planner.staged[day_path]` after `write_logs`.

Expected: `entry_line` and `task_line` are the closed headline `- [x] (**0920-0940** [t:: 20m]) — CAPTURE`. Observed by bob-cli-2r.1, and still the code path: they are empty because the pre-image index hits a blank line in the shifted text.


The Mac close card and any JSON consumer that shows `task_line` or `pomodoro_close.entry_line` render a blank headline when the closed Pomodoro's task lives in the same day file above `## Pomodoros`. The block preview is unaffected. Nothing is written incorrectly; the close itself still rewrites the headline.

## Notes

[2026-10-25T11:41:04Z · bob-cli-an.6.6.6.5.6.5.land] Fixed by batch-7 phase .3 commit ae993b5b: PomodoroCloseSummary records the running entry's Pomodoros-section-relative offset (serde-skipped), and all three close call paths refresh entry_line from the post-edit ledger via refresh_close_headline, reusing the same resolved index for block references; task_line copies the refreshed headline. Name/time/nearest-row fallback handles internal lineup changes. Regressions cover the day-file ^build Work Log shift, no-shift baseline, multiple inserted log lines, repeated names, unnamed sessions, and task_line equality. Lander re-verified 2026-10-25: cargo test --test cli capture::pomodoro_close:: passes and just check exit 0 (2052 CLI tests). Close writes, rounding, homes, and JSON field names unchanged.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-2t: Close summary entry_line is empty when Work Log inserts shift the Pomodoros section [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][1] | Need current status and notes of batch-7 target tasks and the bi prerequisite | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.31.cld][3] | Survey ready beads to assess loopable unattended work for a token-budget research report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.cld/README.md

<!-- sase:referenced-by:end -->
