# Bead: bob-cli-105.2 — The \`recurred from\` relation pair and occurrence-dated, archive-aware IDs

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.2` · **Size:** small
**Created:** 2026-12-16 10:42:04 EST · **Closed:** 2026-12-16 12:35:19 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

chain_primitives: add the `recurred from`/`recurred to` named inverse pair with vectors and docs, reserve it from suggestions and effect config, extract one note+done/ used-ID collector, add mint_occurrence_block_id, and route every mint onto an existing recurring line through it.

## Notes

[2026-12-16T15:46:20Z · bob-cli-105.2] PROPOSED FOLLOW-UP: Finish archive-aware occurrence ID minting: collect IDs from the paired done/ archive plus note, add occurrence-dated minting, and route every recurring-line mint through it; this turn only landed the named inverse pair, effect-config reservation, and relation docs.

[2026-12-16T17:04:51Z · bob-cli-105.2] PROPOSED FOLLOW-UP: Align the two task-sync fixtures with the reconcile prose/paragraph preservation work in bob-cli-104.3 (bob-cli-xd and bob-cli-xc) — just check fails identically on clean HEAD 1c069079 and the patch. In tests/cli/task_status_hooks/sync.rs, task_status_hooks_prunes_duplicate_lines_before_dependency_sync at line 1414 gets 0 removed duplicates vs 1 expected and task_status_hooks_syncs_fixture_and_is_idempotent at line 258 gets 3 struck references vs 2 expected. Reproduced with the clean binary and unchanged tests and fixtures from HEAD.

[2026-12-16T17:35:19Z · bob-cli-105.2] Resolved remaining work from note #1. Verified the reserved inverse labels, typed counts and effect guards, shared occurrence vectors, archive-aware mints, and unchanged second reconcile with a renamed archive. just docs-gen and just docs-check passed. Five capture lanes stayed within the 20% threshold over 100 paired samples each. Final just check passed formatting and Clippy with 16,273 tests passed and 6 ignored. The only two failures match clean 1c069079 exactly and are recorded in the PROPOSED FOLLOW-UP. No epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-105.3](bob-cli-105.3.md) ◐ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.2/README.md) | [bob-cli-105.2](bob-cli-105.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5f8d027`](https://github.com/bobs-org/bob-cli/commit/5f8d0271c79045aaa905c61a50a6be665704862f) | feat(relations): reserve recurring chain labels | [bob-cli-105.2](bob-cli-105.2.md) | 2026-12-16 10:47:08 EST |
| bob-cli | [`004d825`](https://github.com/bobs-org/bob-cli/commit/004d8253419fe6cc008db0463d6742373bed1d56) | feat(tasks): reserve dated recurring task IDs across notes and archives | [bob-cli-105.2](bob-cli-105.2.md) | 2026-12-16 12:36:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.2][1] | Need prior phase notes and design scope before implementation | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.2/README.md

<!-- sase:referenced-by:end -->
