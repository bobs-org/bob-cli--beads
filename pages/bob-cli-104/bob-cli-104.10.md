# Bead: bob-cli-104.10 — Isolate the flaky bob-cli tests from parallel siblings, ctime ticks, and the production deadline

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.10` · **Size:** medium
**Created:** 2026-12-16 09:14:43 EST · **Closed:** 2026-12-16 17:28:08 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

rust-test-isolation: move highlights_ref test temp dirs to unique tempdirs, make the warm_task_facts rewrite change size or mtime, and route unpinned __complete tests through bob_completion_command (bob-cli-s6, bob-cli-xo, bob-cli-gd).

## Notes

[2026-12-16T22:27:27Z · bob-cli-104.10] Verified test isolation: diagrams module 20/20 at --test-threads=16; warm_task_facts rewrite now changes size; __complete CLI tests routed through bob_completion_command (stats, stats_clock, albums_update, snooze, help). Touched highlights_ref test helpers now use tempfile::tempdir. Product temp paths left alone. CLI completion tests passed in isolation.

[2026-12-16T22:28:08Z · bob-cli-104.10] rust-test-isolation: s6 unique tempfile dirs for highlights_ref test helpers so swap_native callers no longer share a pid path (diagrams 20/20 at --test-threads=16); xo warm_task_facts rewrite now changes size instead of restoring same-size mtime; gd unpinned __complete tests in stats, stats_clock, albums_update, snooze, and help routed through bob_completion_command. Product temp paths left alone. Isolated CLI completion tests passed.

[2026-12-16T22:45:00Z · bob-cli-104.10--1] just check recovery: denied clippy on queued_names leftover remove_dir_all after tempfile switch; also applied mechanical clippy on master Took eligibility planner (iter_cloned_collect + needless_borrow) so the isolation gate can compile. diagrams 22/22, queued_names 1/1, warm_task_facts 1/1 at --test-threads=16. No leftover --epic-symbol entries.

[2026-12-16T23:19:35Z · bob-cli-104.10--2] just check recovery: bob-obsidian --lib failed on Took vectors that landed on master. Corrected plan-default source_line 4→5 and recurring-task identity to tasks.md; fail-closed override now excludes the selected identity from ordinary fallback even on validation failure; fresh-row prior-record assertion counts the ledger copy only. Isolation work unchanged. Eligibility 1/1 and retirement 21/21 passed.

## Dependencies

- **Depends on:** [bob-cli-104.9](bob-cli-104.9.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.10.md) | [bob-cli-104.10](bob-cli-104.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e9a7bb4`](https://github.com/bobs-org/bob-cli/commit/e9a7bb4ddd671237040f8dddcdad5633bc421e98) | test(isolation): isolate highlights\_ref tempdirs and unpinned completions | [bob-cli-104.10](bob-cli-104.10.md) | 2026-12-16 18:56:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.10--3][1] | Confirm phase bead status and whether bead_action close is still correct before host completion | 1 |
| read-by | [agent:bob-cli-104.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.10.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md

<!-- sase:referenced-by:end -->
