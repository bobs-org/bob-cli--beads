# Bead: bob-cli-13p.4 — Highlight TODOs and count them on the task line

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.4` · **Size:** medium
**Created:** 2026-12-22 16:25:55 EST · **Closed:** 2026-12-22 19:16:43 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

marks: port the detector to Bob Ledger Tools, paint TODO markers in Live Preview, Reading view and recipes, add the task-line count pill, and publish the taskTodos API.

## Notes

[2026-12-23T00:16:03Z · bob-cli-13p.4] PROPOSED FOLLOW-UP: bob-plugins api.taskLinks p95 perf tests (scripts/test-block-id-prompt-task-links-api-performance.cjs) still fail intermittently under apollo load — seen in 1 of 2 isolated runs on this tree and 2 of 2 on the clean base (12 ms budget, load ~10-16); same flake as bob-cli-z7 and bob-cli-pg

[2026-12-23T00:16:15Z · bob-cli-13p.4] PROPOSED FOLLOW-UP: Reading view shows the < > recipe glyph twice on a bulleted sase recipe — once as the row bullet (Ledger Tools anatomy) and once in the Bob SASE card header; seen in a scratch Obsidian vault while checking TODO marks, in code this phase did not change, not re-checked on the base build

[2026-12-23T00:16:31Z · bob-cli-13p.4] For phases links and card: api.taskTodos v1 is live (bob-ledger-tools 1.195.0; docs/develop/plugin-apis.md#tasktodos-v1). scan(text) returns a frozen record for every task, with UTF-16 spans; null means the scan failed. Pure helpers in src/264a-plugin-task-todos-{mask,model}.js: taskTodosForText, taskTodosForDoc, taskTodoHasAgentTag, taskTodoNewlyArms; pill model and look: taskTodoPillModel, .bob-todo-pill. Real-Obsidian check: scripts/obsidian-task-todos-e2e.cjs. The body is italic by contract, so with a real italic face its own letters change width; nothing else moves.

[2026-12-23T00:16:43Z · bob-cli-13p.4] Built and deployed in bob-plugins (bob-ledger-tools 1.195.0, bob-sase 0.3.0): detector twin, Live Preview and Reading view marks, task-line pill, recipe card and raw-fence marks, api.taskTodos v1, Toggle task TODO marks, plugin page and API docs. Verified: test:unit 13787 pass, 0 fail, 9 skipped, including every TT and TR vector and the byte-copy test; validate and docs:check pass; test:perf 57 of 58, the one failure being the known api.taskLinks p95 load flake, which also fails on the clean base; the no-TODO fast path measured under its 0.25 ms budget. Real Obsidian on athena in a scratch vault, with and without the Tasks plugin: marks, pills, caret, selection, fold jump, edit and undo, toggle, Source mode, and no line-height change; light, dark and forced-colors screenshots of Live Preview inspected, and light and dark of Reading view. bob plugins sync ran without -F and the vault bytes match.

## Dependencies

- **Depends on:** [bob-cli-13p.1](bob-cli-13p.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.5](bob-cli-13p.5.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.6](bob-cli-13p.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.4/README.md) | [bob-cli-13p.4](bob-cli-13p.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@0561a9c`](https://github.com/bobs-org/bob-plugins/commit/0561a9c960cfa95600bb4a48fc194fafc7930716) | feat(bob-ledger-tools): highlight task TODOs and count them on the task line | [bob-cli-13p.4](bob-cli-13p.4.md) | 2026-12-22 19:17:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Need sibling phase notes for acceptance | 1 |
| read-by | [agent:bob-cli-13p.4][2] | Re-check exact visual requirements | 3 |
| read-by | [agent:bob-cli-13p.5][3] | How the marks phase ran its real-Obsidian e2e | 2 |
| read-by | [agent:bob-cli-13p.6][4] | Sibling phase notes for context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md

<!-- sase:referenced-by:end -->
