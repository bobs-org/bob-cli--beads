# Bead: bob-cli-13q.1.1 — Reconcile three versions of a Markdown note

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.1` · **Size:** medium
**Created:** 2026-12-22 18:33:39 EST · **Closed:** 2026-12-22 20:52:05 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

blocks: Build the pure merge planner and synthetic fixtures in bob-cli, accounting for every authored change and returning explicit disagreements.

## Notes

[2026-12-23T01:52:05Z · bob-cli-13q.1.1] Added the pure three-way planner in src/native/vault_block_merge (entry: plan(&MergeInput) -> Merged{text,set_asides} | Refused(reason)) with 40 synthetic fixtures and property tests. Verified: fmt, clippy gate, package-check, and all 17,315 workspace tests pass. Soaked with 5,000 random cases per property (swap sides, one side alone byte for byte, task IDs and counts, parents, no lost edit), then 24 repeat runs with an added order check. Read-only replay of 49 real three-way notes from vault history: 0 refused, 1 genuine competing edit set aside, no task ID lost, and 5 notes each keep a task ID that today's union merge dropped. For bob-cli-13q.1.2: nothing calls the planner yet, so remove the cfg_attr dead_code allowance in src/native.rs when wiring it in; a task without an ID that has identical or lookalike candidates is refused if both sides touched it; badge counts are rebuilt only when both sides were already grouped or the counts themselves collide.

## Dependencies

- **Blocks:** [bob-cli-13q.1.2](bob-cli-13q.1.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.1/README.md) | [bob-cli-13q.1.1](bob-cli-13q.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ae59499`](https://github.com/bobs-org/bob-cli/commit/ae59499f894b21eb8996dbf336d3b2bf38212b90) | feat(vault): plan three-way note merges by block | [bob-cli-13q.1.1](bob-cli-13q.1.1.md) | 2026-12-22 20:53:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.1][1] | Confirm scope and notes before closing | 3 |
| read-by | [agent:bob-cli-13q.1.12][2] | Need the notes earlier phases left for the drill | 1 |
| read-by | [agent:bob-cli-13q.1.2][3] | Need notes from the planner phase that this phase builds on | 1 |
| read-by | [agent:bob-cli-13q.1.5][4] | Sibling phase notes for the resolve contract | 1 |
| read-by | [agent:bob-cli-13q.1.6][5] | Sibling phase notes for contracts the card draws from | 1 |
| read-by | [agent:bob-cli-13q.1.9][6] | Sibling phase notes for queue phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.9/README.md

<!-- sase:referenced-by:end -->
