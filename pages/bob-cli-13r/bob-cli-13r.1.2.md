# Bead: bob-cli-13r.1.2 — Give Bob a protected question type

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.2` · **Size:** medium
**Created:** 2026-12-22 20:33:24 EST · **Closed:** 2026-12-22 22:16:47 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

question-type: add the questions config block, decide what counts as a question task, and stop Pomodoro naming from changing its type.

## Notes

[2026-12-23T03:16:47Z · bob-cli-13r.1.2] The questions: block parses, and warns when its type is missing from types:. src/native/questions.rs is the one predicate (is_question_task, or is_question_of_type when the type is already resolved). Verified end to end in tests/cli/question_type.rs (12 tests): ^dev:pair#build keeps a question typed QUESTION whether or not BUILD existed, naming or renaming its entry keeps it and grows the name, MEET holds it with a warning and reconcile and bob plan accept the pair, ordinary tasks retype as before, #fix still ends a question, bob types rename refuses with config_reference, and without the block nothing changes. Checks: fmt, clippy gate and docs-check pass; library 10880 passed; CLI 5471 passed; 50 other test binaries 989 passed. Also test-merged with origin/master 0fb85eef: clean, library 10921 and CLI 5491 passed. Keystroke cost: none measurable (150 alternating runs per lane, p50 within 0.4 ms), recorded in docs/develop/capture-performance.md. For the plugin phases: tests/fixtures/pomodoro_themes/vectors.json gained an optional 'question' flag and a 'keep' land outcome, so the bob-plugins copy and its routing mirror need both. capture-pomodoro-name JSON gained optional merged{before,after,added} and the question_keeps_type warning.

## Dependencies

- **Blocks:** [bob-cli-13r.1.4](bob-cli-13r.1.4.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13r.1.8](bob-cli-13r.1.8.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.2/README.md) | [bob-cli-13r.1.2](bob-cli-13r.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`91f434c`](https://github.com/bobs-org/bob-cli/commit/91f434ce947e216972d3e8734c365e4c45557603) | feat(types): protect the type of question tasks | [bob-cli-13r.1.2](bob-cli-13r.1.2.md) | 2026-12-22 22:17:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.6][1] | Find the plugin twin phase | 1 |
| read-by | [agent:bob-cli-13r.1.2][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-13r.1.3][3] | Check whether this sibling phase landed before wiring the merge predicate | 4 |
| read-by | [agent:bob-cli-13r.1.4][4] | See what earlier phases landed and noted | 1 |
| read-by | [agent:bob-cli-13r.1.5][5] | Learn what earlier phases landed and noted | 1 |
| read-by | [agent:bob-cli-13r.1.7][6] | Prior phase notes for capture-answer | 1 |
| read-by | [agent:bob-cli-13r.1.8][7] | Need dependency phase outcome and notes before plugin-row | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13p.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.5/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.7/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.8/README.md

<!-- sase:referenced-by:end -->
