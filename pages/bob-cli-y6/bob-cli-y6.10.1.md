# Bead: bob-cli-y6.10.1 — Rust writers stamp witnessed closes

[Bead Pages](../README.md) / [bob-cli-y6.10](bob-cli-y6.10.md) / bob-cli-y6.10.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.10.md) · **Assignee:** `bob-cli-y6.10.1.land`
**Created:** 2026-12-15 05:08:23 EST · **Closed:** 2026-12-15 08:47:36 EST
**Plan:** [202612/rust\_close\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_close_writers.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/rust_close_writers.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-yg][2] | The epic that stamps closed_at with the draft minute, which exposed the Work Log stamp mismatch |
| related | [bead:bob-cli-yh][3] | Its phase 3 reproduced this pre-existing bug and pinned the cancel-label cascade bytes |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_close_writers.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yg/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yh/README.md

<!-- sase:links:end -->

## Description

Every witnessed same-day Rust close writes `[closed_at:: YYYY-MM-DDTHH:MM]` beside its `[completion::]` or `[cancelled::]` through the one close-field pair helper (capture closes, Close Card and mail closes, cancel labels, live Pomodoro closes, project-cancel cascades with one shared minute, task merges); every reopen and re-close strips a stale `closed_at`; recurring lines and reconstructions stay date-only; capture lanes stay inside their latency budgets.

## Notes

[2026-12-15T13:47:36Z · bob-cli-y6.10.1.land] Landed. VERIFIED: read all 3 phases and their notes, the plan, and commits 5d567bb9 / 4d965c3f / de1fecac. task_close_fields is the only closed_at writer and remover: place_close_minute and strip_close_minute, plus a display-only strip in the projects reopen report. Every set strips first, then places a minute only on the close date and never on a recurring line; every clear strips. Every engine takes an explicit Option close minute. Some(now) callers: capture complete_existing_task, both OfferCloseInput builders, relations_cancel, all six capture Pomodoro close sites, projects gesture cancel_pre_edit, sync_engine CascadeInput, and the task_merge command, relations_merge, and transfer MergeContexts. Each uses the same now as its stamp. None, with a reconstruction comment: settle, gcal plan/refile/lifecycle, highlights note, ref_tasks born-closed, stamp_close_date_any_id (ref_scan_flips=date_only), and pomodoro_past (past_pomodoro_closes=date_only). Both DECISIONS were honored. No tests/fixtures, Cargo.toml, or CHANGELOG change. Bench numbers are in 4d965c3f and de1fecac, all within noise. Gates on tip plus landing edits: just check exit 0 (15908 passed, 0 failed) and just docs-check passed. SMOKE (scratch vault, fresh binary, BOB_NOW 2026-10-20 12:00): capture ! and x! write [closed_at:: 2026-10-20T12:00] beside [completion::]. INTEGRATION: the only non-epic commit since the start is 2a10fd6b (docs, no close bytes). The landing fixed two stale capture-close byte examples in docs/reference/capture-syntax.md (!work:prep and x!), checked against the binary. It also dropped the nonexistent bob task complete / cancel writer from the docs/task-instants.md witness table. FOLLOW-UPS: y6.10.1.2#1 sized-close Work Log stamp became new task bob-cli-yg (bug, small; pre-existing deviation from decisions:task-log-entries-are-stamped-at-write). y6.10.1.2#2 flake was +1'd on bob-cli-s6. y6.10.1.3#1 settle ungrouping became new task bob-cli-yh (bug, large; pre-existing, reproduced on the base binary). y6.10.1.3#2 settle clock split became a DISCOVERED ISSUE on bob-cli-y6 (Rust twin of y6 note #3; the documented settle-run minute is not an epic defect). The plan-required shared close-minute fixture was recorded as an update to y6 note #1 (its parity half is now resolved). New bob-cli-yi (bug, small) covers the same phantom bob task cancel/complete in docs/task-types.md. No proposal was declined. epic-symbols: none.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md) | [bob-cli-y6.10.1](bob-cli-y6.10.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c1cbd7b`](https://github.com/bobs-org/bob-cli/commit/c1cbd7b8253f146214cc38053e71597d2f95468e) | docs: show closed\_at in capture-syntax close examples and drop a phantom witness-table writer | [bob-cli-y6.10.1](bob-cli-y6.10.1.md) | 2026-12-15 08:49:03 EST |
| bob-cli--plans | [`bob-cli--plans@9d5a016`](https://github.com/bobs-org/bob-cli--plans/commit/9d5a0162a32bce55d22868e23edb5fe35da59565) | chore(plans): mark rust\_close\_writers done after the bob-cli-y6.10.1 landing | [bob-cli-y6.10.1](bob-cli-y6.10.1.md) | 2026-12-15 08:49:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.10.1.3][1] | Need the epic context and sibling phases | 1 |
| read-by | [agent:bob-cli-y6.10.1.land][2] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:bob-cli-y6.land][3] | Need nested child epic scope, children, and landing notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
