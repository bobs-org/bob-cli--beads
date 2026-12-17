# Bead: bob-cli-109.1.1 — Record past Pomodoros by task identity in bob-cli

[Bead Pages](../README.md) / [bob-cli-109.1](bob-cli-109.1.md) / bob-cli-109.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.md) · **Assignee:** `bob-cli-109.1.1.land`
**Created:** 2026-12-16 16:06:56 EST · **Closed:** 2026-12-17 03:29:40 EST
**Plan:** [202612/took\_record\_engine.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_record_engine.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/took_record_engine.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_record_engine.md

<!-- sase:links:end -->

## Description

The internal Rust planner moves exactly one eligible task's link and child notes to a new past session or consumes the link for zero, preserving all other retirement destinations and ordinary capture and reconcile behavior.

## Notes

[2026-12-17T05:17:36Z · bob-cli-109.1.1.land] LAND AUDIT AND FOLLOW-UP TRIAGE (before repair tale). Reviewed all four closed phases and seven notes. No phase NO COMMIT entries. Parent phase bob-cli-109.1 note #1 concerns its planning launch only, which produced plan:202612/took_record_engine.md and four implementation phases. Code is present in 039b70a9, 0d219e49, fde437e6, 055ff47c, cd7d3a9b, db7e061e and 5afc85ac. Placement note #1's OOM was superseded by #2's successful 10 lib / 64 CLI run. Two proposals, both resolved. bob-cli-109.1.1.3 #3 declined as already repaired inside this epic. The merged lint changes are in e9a7bb4d (lines.to_vec and source_relative without extra borrows), retained at 5afc85ac. cd7d3a9b only clarified the overlapping fallback and fixture changes. bob-cli-109.1.1.4 #1 declined after sase_new_task searches and active epic sweep. bob-cli-105.10 reported the stale undated !sase:water assertion, bob-cli-105.13 fixed it in d7a2059d and reports passing tests. The expected text now matches task_recur/spawn.rs. bob-cli-105 closed, 45f4f4f3 changes only InvalidRule in the refusal mapping. No outstanding task, +1 or active epic issue to file. Since the first Took commit I reviewed 17 other commits through origin/master 45f4f4f3. Recurring ! completion now spawns occurrences, while Took still explicitly excludes recurrence per scope. Next / Blocked marks agree with is_completable_status. Release, PDF, requirement layout, other isolation and doc changes need no Took wiring. Both symbol scans empty, just symvision unavailable. Parent stays open pending the repair and verification.

[2026-12-17T05:18:22Z · bob-cli-109.1.1.land] REMAINING WORK after source review at 5afc85ac. Absolute completed paths and compute_link_statuses in capture/task_complete.rs cannot match the relative Took override directly. The assemble tests hand-build relative statuses. The two-note snapshot also loses staged home policy and sibling or successor edits. Confirmed prose data loss with an isolated Rust probe using the actual retirement guard, entry_block_end and apply_empty_pomodoro_plan on the post-removal deletion set. When an indented non-list paragraph is left after the sole link, the guard saves only the headline and still deletes the paragraph. The reconcile-twice test calls scoped retirement twice, and attribute_closed_minutes bypasses the production credit reader. Missing verification includes real reconcile, attribution, inserted successor and AlreadyDone zero with notes, plus the combined just check and warm release A/B. A single medium repair tale will finish these items and close this epic and its parent phase.

[2026-12-17T08:29:40Z · bob-cli-109.1.1.land--5] Closed after repairing Took's staged-capture adapter and full-overlay settle path: absolute completion/status identities are normalized at the Took boundary; the real CaptureBatchPlanner adapter, inserted successor and inherited settings are exercised; already-Done zero stays ledger-only; whole-settle CRLF/no-final-newline and production reconcile-twice regressions pass. The §1 bug fixture settles to 1450–1455 READ with the job sibling retained and recomputed metrics. Tests: `cargo test --lib took` 39/39; `just check` exit 0 (10,297 lib tests plus workspace suites); adapter and whole-settle regression tests pass. `epic-symbols bob-cli-109.1.1` is clear. Phase 3 lint repair is e9a7bb4d; phase 4 stale recurring assertion repair is d7a2059d. Both audit proposals were declined: phase 3 #3 was already repaired inside this epic; phase 4 #1 had no distinct follow-up after `sase_new_task` searches and the active-epic sweep. `just symvision` is unavailable (no Justfile recipe). Local warm release A/B on apollo, fa73a6ed vs repaired, 30 samples and 5 warmups per binary/lane, nearest-rank p50/p95: shared `dry-run-plain` 12.702/14.391 ms vs 11.450/13.640 ms; `!bob:target` 15.062/19.109 ms vs 14.114/18.119 ms (-5.2% p95); `x=build` 14.489/18.042 ms vs 13.401/16.972 ms (-5.9% p95). Output sizes and row counts matched across binaries (1,012/0, 2,533/0, 3,112/0); fixture status stayed unchanged. No repeatable >20% regression; all measured p95s are below the 150 ms settled-preview budget.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.1.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.1.land.md) | [bob-cli-109.1.1](bob-cli-109.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`81fe199`](https://github.com/bobs-org/bob-cli/commit/81fe1996cb816d1a580e5b855f3a8408fdfccf4b) | fix(native): repair took capture and record flows | [bob-cli-109.1.1](bob-cli-109.1.1.md) | 2026-12-17 04:00:11 EST |
