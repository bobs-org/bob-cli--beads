# Bead: bob-cli-su.2 — Additive auto\_apply and accelerator on capture-complete

[Bead Pages](../README.md) / [bob-cli-su](README.md) / bob-cli-su.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1io](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1io.md) · **Assignee:** `bob-cli-su.2` · **Size:** medium
**Created:** 2026-12-01 14:58:16 EST · **Closed:** 2026-12-01 17:12:16 EST
**Plan:** [202612/capture\_type\_unique\_prefix\_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md)

## Description

wire-auto-apply: in bob-cli, emit an additive `auto_apply` object (index, peel, overtype) on task_type, pomodoro_start_name, and pomodoro_past_name responses when the query is a unique prefix of one configured type, guarded by blockers and a re-parse check. It adds a per-row `accelerator`, docs, and the worked-example tests.

## Notes

[2026-12-01T22:12:16Z · bob-cli-su.2] Implemented unique-prefix auto_apply and per-row accelerators for task_type, pomodoro_start_name, and pomodoro_past_name with configured-vocabulary, hidden/clock/Today blockers, and parser recheck. Focused CLI examples passed; just docs-check passed. epic-symbols reported none.

## Dependencies

- **Depends on:** [bob-cli-su.1](bob-cli-su.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-su.4](bob-cli-su.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-su.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.2/README.md) | [bob-cli-su.2](bob-cli-su.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e440758`](https://github.com/bobs-org/bob-cli/commit/e440758ab82158d9a9e68ef5bb5146b3bb583376) | feat(capture): add guarded configured-type auto-apply | [bob-cli-su.2](bob-cli-su.2.md) | 2026-12-01 17:13:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-su.2][1] | Need the final phase scope, notes, and symbol obligations before closing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.2/README.md

<!-- sase:referenced-by:end -->
