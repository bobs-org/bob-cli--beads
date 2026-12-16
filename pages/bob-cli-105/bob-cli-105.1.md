# Bead: bob-cli-105.1 — A pure recurrence rule engine pinned to Tasks 8.7.0 by golden vectors

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.1` · **Size:** medium
**Created:** 2026-12-16 10:42:04 EST · **Closed:** 2026-12-16 12:23:06 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

rule_engine: add src/native/task_recur/ with rule parsing for Tasks' English grammar, next-date math (due > scheduled > start, offsets kept, `when done` from the gesture day), upcoming runs, plain-English labels, and Bob's shorthand. Pin it with tests/fixtures/task_recur/rule_vectors.json generated from Tasks 8.7.0's own Recurrence. Unparseable and undated rules refuse by name.

## Notes

[2026-12-16T17:23:06Z · bob-cli-105.1] rule_engine done: src/native/task_recur/ (rule parse+date math+describe, shorthand, 5 unit tests) pinned by tests/fixtures/task_recur/rule_vectors.json (67 cases, expected dates computed by Tasks 8.7.0 Recurrence via generator, TZ America/New_York); task.rs normalize_recurrence delegates to the engine; docs/recurring-tasks.md + nav/contracts/llmstxt/README registry wired. Verified: cargo fmt clean, full justfile clippy gate clean on lib+unit tests, task_recur/dataview/tasks/tasks_parity/dataview_parity/task_move/task_cancel/project_cancel/task_complete suites green, just docs-gen + docs-check green. Full workspace just check not run (exceeds turn limit); external obsidian-tasks checkout left at tag 8.7.0 for regen.

## Dependencies

- **Blocks:** [bob-cli-105.3](bob-cli-105.3.md) ◐ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.1/README.md) | [bob-cli-105.1](bob-cli-105.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c2679e5`](https://github.com/bobs-org/bob-cli/commit/c2679e5d2c7632767a0500a682b169d82bf6d048) | feat(task-recur): add recurrence rule engine with Tasks-parity vectors and docs | [bob-cli-105.1](bob-cli-105.1.md) | 2026-12-16 12:24:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.1][1] | Need full phase scope including notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.1/README.md

<!-- sase:referenced-by:end -->
