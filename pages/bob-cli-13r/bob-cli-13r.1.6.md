# Bead: bob-cli-13r.1.6 — Refuse Done on every Bob path until the answer is filed

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.6` · **Size:** medium
**Created:** 2026-12-22 20:33:26 EST · **Closed:** 2026-12-23 03:22:28 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

close-rule: check every open-to-Done change in capture and bob agents accept with one shared rule that names the question.

## Notes

[2026-12-23T08:22:14Z · bob-cli-13r.1.6] PROPOSED FOLLOW-UP: CLI moves should keep an inherited question type — `bob task move` and a capture move (`@asks+ask > @home`) do not write `[type:: QUESTION]` when only the old note (task_type:) made the task a question, so it becomes an ordinary task and a later run can finish it without a filed answer. Obsidian moves already write the type. Verified on a scratch vault; the close rule covers a move and a close in one draft.

[2026-12-23T08:22:28Z · bob-cli-13r.1.6] Every bob path that can finish a task refuses with question_answer_required until the answer is filed, and a refusal changes no file. Shared check: src/native/questions/close.rs, run as the last gate of capture and bob task relate, and in bob agents accept before it writes. tests/cli/question_closing.rs drives 12 ways (toggle, x!1, 5x!1, x!, x==!1, relation label, subtask with parent, --took, -x offer, task relate, accept, accept with a subtask): dry run returns the bob questions file form, the real run refuses with the vault unchanged, and it succeeds after filing. It also covers cancel, duplicate and merge staying allowed, and the off state for every way. docs/questions.md lists every writer of Done as covered or unable to reach a question. Verified on origin/master 238b9d85d: fmt, clippy gate, 17605 tests, just docs-check, all passing. Keystroke A/B: ordinary lanes unchanged; the one-question preview with its form is 139 ms p50 / 160 ms p95 against a 150 ms budget, after removing repeated vault reads (bob questions file -d 245 to 101 ms). Not covered: a tick in Obsidian (close-guard phase), and a question moved by the CLI in an earlier run (see the follow-up note).

## Dependencies

- **Blocks:** [bob-cli-13r.1.10](bob-cli-13r.1.10.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.5](bob-cli-13r.1.5.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13r.1.7](bob-cli-13r.1.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.6/README.md) | [bob-cli-13r.1.6](bob-cli-13r.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f526336`](https://github.com/bobs-org/bob-cli/commit/f526336386a44684aa3f0705c05899916bc7e2b2) | feat(questions): keep a question open until its answer is filed | [bob-cli-13r.1.6](bob-cli-13r.1.6.md) | 2026-12-23 03:23:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.6][1] | Find the plugin twin phase | 1 |
| read-by | [agent:bob-cli-13r.1.10][2] | What the Done refusal phase delivered | 1 |
| read-by | [agent:bob-cli-13r.1.5][3] | Neighbor phase scope | 1 |
| read-by | [agent:bob-cli-13r.1.6][4] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-13r.1.7][5] | Prior phase notes for capture-answer | 1 |
| read-by | [agent:bob-cli-13r.1.9][6] | How an earlier plugin phase deployed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13p.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.10/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.9/README.md

<!-- sase:referenced-by:end -->
