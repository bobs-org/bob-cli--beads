# Bead: bob-cli-s8.6 — bob-cli: Gaps period fact, pooled coverage, When chart data, briefs, and cross-surface parity

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.6` · **Size:** large
**Created:** 2026-11-30 04:07:07 EST · **Closed:** 2026-11-30 21:51:51 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

## Description

periods-gap-time: append gaps to the period facts with a pooled coverage hint, emit charts.when (week weave rows, child span columns), feed gaps to periods brief, and prove every surface reports the same settled totals.

## Notes

[2026-12-01T02:51:51Z · bob-cli-s8.6--7] Completed per plan:202611/periods_gap_time.md and parent phase scope. Evidence: implementation commit 16c16f6985ba33f55a48e083924edbc8d6456b69; focused tests passed: no_span_is_missing_and_future_rows_do_not_read_timed_placeholders, all_time_when_column_uses_metric_points_beyond_the_day_span_cap, hidden_gaps_hide_the_fact_hint_and_brief_rows_but_keep_when_data, period_gap_time_matches_stats_agenda_pomodoro_and_briefs; just check passed (monitor 2tbfw8k0qd4m) and just docs-check passed (monitor 76apb01dzezn). epic-symbols reported no entries.

## Dependencies

- **Depends on:** [bob-cli-s8.4](bob-cli-s8.4.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s8.5](bob-cli-s8.5.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.8](bob-cli-s8.8.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.6.md) | [bob-cli-s8.6](bob-cli-s8.6.md) | 6 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`16c16f6`](https://github.com/bobs-org/bob-cli/commit/16c16f6985ba33f55a48e083924edbc8d6456b69) | feat(periods): add Gap Time reports and briefs | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 18:54:13 EST |
| bob-cli | [`ced61d5`](https://github.com/bobs-org/bob-cli/commit/ced61d55176a6aaaec052efd9b272d6d5badab48) | test(periods): fix Gap Time integration fixtures | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 19:18:29 EST |
| bob-cli | [`93784f4`](https://github.com/bobs-org/bob-cli/commit/93784f454737ded6735f58fe664c2841dbd4b5b7) | docs(reference): trim pages to meet word budgets | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 20:09:28 EST |
| bob-mac-capture | [`bob-mac-capture@03fd884`](https://github.com/bobs-org/bob-mac-capture/commit/03fd884b1811ce873f74438efa3da30c82bf2700) | docs(mac-capture): trim references to meet site budget | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 20:10:21 EST |
| bob-cli | [`8f6d648`](https://github.com/bobs-org/bob-cli/commit/8f6d648edffb2261671beb202142e059896a0109) | docs: repair capture token gate and contract snapshot | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 20:46:06 EST |
| bob-cli | [`4fe01f6`](https://github.com/bobs-org/bob-cli/commit/4fe01f61a0736de5a1472926f0ccd44fd897ef9f) | docs(capture): index relation label spelling for search | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 21:20:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.6--2][1] | Need the approved Gap Time phase scope and evidence before finishing and closing it | 1 |
| read-by | [agent:bob-cli-s8.6--3][1] | Verify assigned phase scope, status, plan link, and evidence before resolving symbols and closing | 1 |
| read-by | [agent:bob-cli-s8.6--4][1] | Verify the approved phase scope and close criteria after required gates | 1 |
| read-by | [agent:bob-cli-s8.6--5][1] | Verify the approved phase scope and evidence before closing the Gap Time phase | 1 |
| read-by | [agent:bob-cli-s8.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-sg.land][3] | Need child scope and notes for its newly introduced search-smoke failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s8.6.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.land/README.md

<!-- sase:referenced-by:end -->
