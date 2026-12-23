# Bead: bob-cli-13r.1.3 — Teach Bob the answer bullet

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.3` · **Size:** medium
**Created:** 2026-12-22 20:33:24 EST · **Closed:** 2026-12-22 22:18:44 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

answer-row: add the answer row to the task anatomy, with its zone, shared vectors, every transfer path, and the intent digest exclusion.

## Notes

[2026-12-23T03:18:19Z · bob-cli-13r.1.3] PROPOSED FOLLOW-UP: Tell task merge when its target is a question — MergeContext.target_is_question is false at all three production sites (src/native/task_merge/command.rs merge_context, src/native/capture/relations_merge.rs, src/native/capture/transfer.rs), because the shared question predicate from bob-cli-13r.1.2 had not landed. Until it is set there, every merge copies a source answer as a note, and adoption runs only in tests (MG30, MG31, MG33, MG34). When wiring it: add an off-state test, drop the "No merge gesture recognizes question tasks yet" sentence in docs/task-merge.md, and leave an adopted answer out of moved_note_count in src/native/capture_complete/transfer_assist.rs.

[2026-12-23T03:18:32Z · bob-cli-13r.1.3] PROPOSED FOLLOW-UP: The glossary sase-block entry still says the recipe sits in Zone 3 — it is Zone 4 now that the answer has its own zone. This epic does not authorize editing that note.

[2026-12-23T03:18:38Z · bob-cli-13r.1.3] For the bob-plugins phase: copy the changed vector files byte for byte (TA34-TA40, RL89-RL104, RW111-RW115, TT40, TR28, SP78-SP79). The Ctrl+Shift+Alt+N promotion lives in the plugin and must turn the answer into a ## Notes bullet without its marker, as docs/task-anatomy.md now says.

[2026-12-23T03:18:44Z · bob-cli-13r.1.3] Bob reads the answer bullet as its own row in a new zone after the Cancel Log. Vectors and tests cover tidy, first requirement, move, archive, restore, split, merge, promotion, duplicate answers, TODO counts and request snapshots. intent_digest is equal before and after an answer. A CLI test moves, archives and restores a question and checks the answer bytes and both links at each step. Also taught the newly landed vault block merge about the row. On base 0fb85eef: 17,400 tests passed, 0 failed; lint, fmt, docs-gen and docs-check pass. No epic symbols left. Merge adoption stays off until the question predicate is wired (see follow-up).

## Dependencies

- **Blocks:** [bob-cli-13r.1.4](bob-cli-13r.1.4.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13r.1.8](bob-cli-13r.1.8.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.3/README.md) | [bob-cli-13r.1.3](bob-cli-13r.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`94c80dd`](https://github.com/bobs-org/bob-cli/commit/94c80dd403d0714ba9bc575e0c40a1e08dd5dfb5) | feat(tasks): give a task's answer its own row and zone | [bob-cli-13r.1.3](bob-cli-13r.1.3.md) | 2026-12-22 22:20:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.6][1] | Find the plugin twin phase | 1 |
| read-by | [agent:bob-cli-13r.1.3][2] | Recheck status and notes before closing | 2 |
| read-by | [agent:bob-cli-13r.1.4][3] | See what earlier phases landed and noted | 1 |
| read-by | [agent:bob-cli-13r.1.5][4] | Learn what earlier phases landed and noted | 1 |
| read-by | [agent:bob-cli-13r.1.7][5] | Prior phase notes for capture-answer | 1 |
| read-by | [agent:bob-cli-13r.1.8][6] | Need dependency phase outcome and notes before plugin-row | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13p.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.8/README.md

<!-- sase:referenced-by:end -->
