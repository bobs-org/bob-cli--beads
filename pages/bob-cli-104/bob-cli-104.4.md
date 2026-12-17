# Bead: bob-cli-104.4 — Fix the cancel prune list-marker bug and make direct cancel keep notes

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.4` · **Size:** medium
**Created:** 2026-12-16 09:14:41 EST · **Closed:** 2026-12-16 12:41:10 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

cancel-keeps-notes: stop remove_token_and_normalize_gap from trimming into the list marker (bob-cli-xb) and, per direct_cancel_notes, give prune_daily's cancel callers the reconcile keep-notes rule (bob-cli-xa), syncing the cancel vectors to bob-plugins.

## Notes

[2026-12-16T16:25:16Z · bob-cli-104.4] PROPOSED FOLLOW-UP: Decide whether deferred Pomodoro-link cleanup should preserve authored child notes; direct cancellation preserves them while deferral pruning remains unchanged by this phase decision.

[2026-12-16T17:20:41Z · bob-cli-104.4--2] PROPOSED FOLLOW-UP: Investigate the pre-existing task_status_hooks sync test failures. The initial full check at ba1d325f5 and clean-base commit 1c0690796 reproduce the same two failures: task_status_hooks_syncs_fixture_and_is_idempotent (sync.rs:258, left 3/right 2) and task_status_hooks_prunes_duplicate_lines_before_dependency_sync (sync.rs:1414, left 0/right 1). Clean-base run: 7 passed, 2 failed; initial CLI target: 5172 passed, 2 failed. Monitor evidence: m2ca7n4cak7v, egt4xbc4q72m.

[2026-12-16T17:40:42Z · bob-cli-104.4--3] VERIFICATION: primary SHA ba1d325f504beb2bc6c9a6a824ba1c42b3054986; bob-plugins SHA debfa1a2887336782df6232d2c173250beb5557c. Scope: child IDs bob-cli-xb and bob-cli-xa; direct_cancel_notes=yes. Before: the initial CLI target had 5172 passed and 2 failed; clean-base commit 1c0690796 had 7 passed and 2 failed with the same task_status_hooks_syncs_fixture_and_is_idempotent assertion (sync.rs:258, left 3/right 2) and task_status_hooks_prunes_duplicate_lines_before_dependency_sync assertion (sync.rs:1414, left 0/right 1), recorded as a proposed follow-up with monitor evidence m2ca7n4cak7v and egt4xbc4q72m. Initial just docs-check passed; initial plugin npm test stopped in preflight because editor dependencies were missing/stale. After: checkout restored to master at primary SHA; just docs-check passed. After npm ci, npm test passed: unit 12632 passed, 6 skipped; perf 48 passed; docs inventory check passed. npm run docs:check passed all implemented gates (docs unit tests 449 passed, 1 skipped); monitor d93nn1pwg256 exit 0. Both repositories were clean at the stated SHAs.

[2026-12-16T17:41:10Z · bob-cli-104.4--3] Verified on primary SHA ba1d325f504beb2bc6c9a6a824ba1c42b3054986 and bob-plugins SHA debfa1a2887336782df6232d2c173250beb5557c. Phase children bob-cli-xb and bob-cli-xa; direct_cancel_notes=yes. just docs-check passed. After npm ci, npm test passed (12632 unit tests passed, 6 skipped; 48 perf tests passed), and npm run docs:check passed all implemented gates (449 docs tests passed, 1 skipped). Initial and clean-base task_status_hooks sync failures matched and are recorded as a proposed follow-up.

## Dependencies

- **Depends on:** [bob-cli-104.3](bob-cli-104.3.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-104.5](bob-cli-104.5.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.4.md) | [bob-cli-104.4](bob-cli-104.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ba1d325`](https://github.com/bobs-org/bob-cli/commit/ba1d325f504beb2bc6c9a6a824ba1c42b3054986) | fix(task-cancel): preserve notes and list markers | [bob-cli-104.4](bob-cli-104.4.md) | 2026-12-16 11:44:33 EST |
| bob-plugins | [`bob-plugins@debfa1a`](https://github.com/bobs-org/bob-plugins/commit/debfa1a2887336782df6232d2c173250beb5557c) | fix(pomodoro): preserve cancel notes | [bob-cli-104.4](bob-cli-104.4.md) | 2026-12-16 11:45:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.5][1] | Check prior evidence and planned ownership for the two task_status_hooks assertions found while verifying 104.5 | 1 |
| read-by | [agent:bob-cli-104.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-105.4][3] | Need to know if cancel prune landed so lifecycle_planner can rebase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-105.4/README.md

<!-- sase:referenced-by:end -->
