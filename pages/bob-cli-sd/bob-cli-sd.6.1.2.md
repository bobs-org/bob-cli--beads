# Bead: bob-cli-sd.6.1.2 — Ship the transactional relate CLI, completion, and documentation

[Bead Pages](../README.md) / [bob-cli-sd.6.1](bob-cli-sd.6.1.md) / bob-cli-sd.6.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.md) · **Assignee:** `bob-cli-sd.6.1.2` · **Size:** medium
**Created:** 2026-12-01 11:39:49 EST · **Closed:** 2026-12-01 14:54:57 EST
**Plan:** [202612/task\_relate.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_relate.md)

## Description

command: use the bridge in bob task relate with TaskCommandShell, bounded re-planning, guarded writes, one scoped commit, sync/offline modes, capture-compatible offers and errors, human and schema-v1 JSON output, alphabetical registration, completion, generated docs, and command-level parity and lifecycle tests.

## Notes

[2026-12-01T19:54:57Z · bob-cli-sd.6.1.2--3] Closed by explicit `sase stitch create -B close` after create_commit landed c56a1203 ("feat(tasks): add transactional task relate command"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-sd.6.1.2` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-sd.6.1.1](bob-cli-sd.6.1.1.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.6.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.2.md) | [bob-cli-sd.6.1.2](bob-cli-sd.6.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c56a120`](https://github.com/bobs-org/bob-cli/commit/c56a1203209e063ad6ca936a1db7ff5ab3f63145) | feat(tasks): add transactional task relate command | [bob-cli-sd.6.1.2](bob-cli-sd.6.1.2.md) | 2026-12-01 14:54:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.6.1.2--3][1] | Verify the assigned task scope and acceptance criteria before committing its completed implementation. | 1 |
| read-by | [agent:bob-cli-sd.6.1.land--1][2] | nested landing close: inspect children and parent phase before close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.land.md

<!-- sase:referenced-by:end -->
