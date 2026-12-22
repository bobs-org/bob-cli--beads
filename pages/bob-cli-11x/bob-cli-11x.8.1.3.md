# Bead: bob-cli-11x.8.1.3 — Stage project residents and write dependency edges

[Bead Pages](../README.md) / [bob-cli-11x.8.1](bob-cli-11x.8.1.md) / bob-cli-11x.8.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.md) · **Assignee:** `bob-cli-11x.8.1.3` · **Size:** medium
**Created:** 2026-12-21 18:48:29 EST · **Closed:** 2026-12-22 00:01:43 EST
**Plan:** [202612/project\_bullet\_relationships.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_bullet_relationships.md)

## Description

dependencies: Reserve and mint resident IDs, register staged identities, and execute vault and draft & and * in both directions through the shared writers. Prove project guards, freshness, rollback and graph costs.

## Notes

[2026-12-22T05:01:14Z · bob-cli-11x.8.1.3] HANDOVER for links, relations and picker: src/native/capture/project_rows.rs owns row edges. plan.rs hands plan_project_note_item a ProjectRowPlan; it mints before the first render, binds rows by AuthoredSubBullet.draft_row, and writes edges after link placement. Pass 2 writes edges to later items. ParsedDependency.home is the proven note path; typed locators leave it None and always get the full graph check. Open for links: a :id row that ends up blocked is linked and then unlinked (consumed_links reports it), task_links and offer line/status are not refreshed after row edges, and settle_deferred_pomodoro_links skips rows. Open for relations: relation edges that touch a row are still dropped, and relation refs use the note name, not home, so a same-named vault note can shadow them. A bad vault locator on a row reports its own error before the public gate. The gate refuse_unwired_row_relationships is unchanged.

[2026-12-22T05:01:23Z · bob-cli-11x.8.1.3] PROPOSED FOLLOW-UP: a deferred :id link raises a project ^prj to Next — reproduced on the base commit: `Plan trip @home^trip@`, `Call @bob:call &- &^x`, `X @bob^x` leaves the new ^prj task as [*]. settle_deferred_pomodoro_links promotes every open Ready prerequisite without excluding ^prj. Decide whether that is intended.

[2026-12-22T05:01:28Z · bob-cli-11x.8.1.3] PROPOSED FOLLOW-UP: dependency edges between new tasks are slow even with no vault graph pass — on a 275-note scratch vault eight tasks dry-run in 19 ms p50, and 66 ms with seven edges. Same on the base commit for ordinary items; project rows match it (61 ms). The cause was not profiled.

[2026-12-22T05:01:43Z · bob-cli-11x.8.1.3] Planner writes & and * edges to and from new-project task rows, vault and draft, both directions. Verified: 16 new planner tests, including two 64-graph oracles (25 DAGs byte-identical to typed locators or, where all-* changes write order, equal edge sets; 39 cyclic graphs refused with files unchanged), minted-ID collisions, mirrors off, project guards, moves, same-named notes, a real commit, and rollback of catalog, day and tasks on each failed write. Newborn chains build 0 vault graphs; mixed drafts build as many as an ordinary item; no extra process. Finished tree: 10703 lib tests, fmt and clippy gate pass. All other test binaries (5350 CLI, 989 other) passed on the same product code; only unit-test files changed after. docs-check fails on glossary.md and decisions.md generated drift, untouched here and already noted on bob-cli-11x.8.1.1. Benchmarks level with base. Public gate still refuses these drafts, as planned.

## Dependencies

- **Depends on:** [bob-cli-11x.8.1.2](bob-cli-11x.8.1.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11x.8.1.4](bob-cli-11x.8.1.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.8.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.3/README.md) | [bob-cli-11x.8.1.3](bob-cli-11x.8.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9e69e91`](https://github.com/bobs-org/bob-cli/commit/9e69e910129d8934d9add11bb39b5d06537cda10) | feat(capture): write dependency edges for project task rows | [bob-cli-11x.8.1.3](bob-cli-11x.8.1.3.md) | 2026-12-22 00:02:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.8.1.2][1] | Need the boundary with the next phase | 1 |
| read-by | [agent:bob-cli-11x.8.1.3][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-11x.8.1.4][3] | Prior phase notes and boundary | 2 |
| read-by | [agent:bob-cli-11x.8.1.5][4] | Sibling phase notes and boundaries for relations phase | 1 |
| read-by | [agent:bob-cli-11x.8.1.6][5] | Need earlier phase handover notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.6/README.md

<!-- sase:referenced-by:end -->
