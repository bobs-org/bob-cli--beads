# Bead: bob-cli-15g.1.4 — File each note where its tag says

[Bead Pages](../README.md) / [bob-cli-15g.1](bob-cli-15g.1.md) / bob-cli-15g.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.4` · **Size:** medium
**Created:** 2026-12-23 21:07:33 EST · **Closed:** 2026-12-24 00:30:10 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

## Description

routing: split the pull writer into one reusable batch per destination note, recover every destination, and file #+project notes there.

## Notes

[2026-12-24T05:30:02Z · bob-cli-15g.1.4] PROPOSED FOLLOW-UP: teach the plugin twins of task_todos that `⚠️ **KEEP ROUTE:**` is a Bob warning row — bob-cli `is_bob_warning` and docs/task-todos.md now exclude it from TODO counts like the GMAIL ROUTE row, but the shared vectors in tests/fixtures/task_todos/vectors.json (copied byte for byte by bob-plugins) were left unchanged, so add a vector and update the twins together.

[2026-12-24T05:30:10Z · bob-cli-15g.1.4] Verified: sase tool run check passes (exit 0), just docs-check passes, just docs-gen is current. pull.rs writes one receipt-backed batch per destination through the new batch.rs. tests/gkeep_pull_routes.rs pins: #+name filing with tags gone, sase block without #agent, KEEP ROUTE row, revisions, link parents and @name conflicts, one failed destination at every fault step not stopping the others, one scoped commit, missing inbox only when needed, stuck batches, pull vs migrate-tasks recovery, and agent refusal. Fake adapter and synthetic notes only; no live Keep command was run and the vault was not touched.

## Dependencies

- **Depends on:** [bob-cli-15g.1.3](bob-cli-15g.1.3.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15g.1.5](bob-cli-15g.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.4/README.md) | [bob-cli-15g.1.4](bob-cli-15g.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2eb7e66`](https://github.com/bobs-org/bob-cli/commit/2eb7e66f9ac609a88ed60dbb59747cf3cbc4d547) | feat(gkeep)!: file each Keep note where its tag says | [bob-cli-15g.1.4](bob-cli-15g.1.4.md) | 2026-12-24 00:31:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.4][1] | Confirm the bead closed | 3 |
| read-by | [agent:bob-cli-15g.1.5][2] | Predecessor's notes shape the handoff phase | 1 |
| read-by | [agent:bob-cli-15g.1.7][3] | Need earlier phases' notes and follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md

<!-- sase:referenced-by:end -->
