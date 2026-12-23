# Bead: bob-cli-13p.1 — Find and count a task's TODOs in bob

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.1` · **Size:** medium
**Created:** 2026-12-22 16:25:54 EST · **Closed:** 2026-12-22 17:55:51 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

detector: add the one Rust TODO detector, its shared vectors, card wording and contract page, and report each request's TODOs in bob agents requests.

## Notes

[2026-12-22T22:55:51Z · bob-cli-13p.1] Added the TODO detector (src/native/task_todos.rs, with mask.rs for inline exclusions and card.rs for wording), the shared fixtures in tests/fixtures/task_todos/ (vectors.json TT1-TT39, card.json TC1-TC25, arming.json TR1-TR27), docs/task-todos.md, and todo_count/todos[] on every bob agents requests record (schema stays 3), using marker_rule=colon. Verified on the final tree: cargo fmt --check, clippy with the just check flags, and every test binary pass (10836 lib, 5429 cli, 989 other), run as parallel parts of just check; just docs-check passes. digest, intent_digest, note_revision and recipe revision match values recorded from bob 0.10.0+168.g453140b. On the live vault (read-only) ^tasks-todos counts 0. For later phases: note_todos/todos_for_note return the records, is_armed/newly_arms decide arming, card::card_copy builds the wording, and TodoItem.body (not excerpt) is the text to bind a digest to. Choices the plan left open, all pinned by vectors: rows under managed links, wires and Bob warning rows do not count; quoted lines do not count; a stub ignores comments; an unclosed comment hides the rest of the note; carry has its own card wording beside split.

## Dependencies

- **Blocks:** [bob-cli-13p.10](bob-cli-13p.10.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.2](bob-cli-13p.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.4](bob-cli-13p.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.1/README.md) | [bob-cli-13p.1](bob-cli-13p.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d28bf06`](https://github.com/bobs-org/bob-cli/commit/d28bf06f25c0870e2f17e8e66db9a29f4df75b07) | feat(agents): count a task's unfinished TODOs in requests | [bob-cli-13p.1](bob-cli-13p.1.md) | 2026-12-22 17:56:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.1][1] | Confirm the phase closed | 2 |
| read-by | [agent:bob-cli-13p.11][2] | Need sibling phase notes for acceptance | 1 |
| read-by | [agent:bob-cli-13p.2][3] | See what the prerequisite phase delivered | 1 |
| read-by | [agent:bob-cli-13p.4][4] | See what phase 1 landed | 1 |
| read-by | [agent:bob-cli-13p.6][5] | Sibling phase notes for context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md

<!-- sase:referenced-by:end -->
