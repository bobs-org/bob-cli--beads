# Bead: bob-cli-13r.1.4 — List questions and write answers from the command line

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.4` · **Size:** medium
**Created:** 2026-12-22 20:33:25 EST · **Closed:** 2026-12-22 23:56:49 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

answer-command: add bob questions list and answer, and report question state on agent requests without the answer text.

## Notes

[2026-12-23T04:56:27Z · bob-cli-13r.1.4] For file-record, close-rule, and sase bob answer: the contract is docs/questions.md (states, digest, refusals, JSON). In Rust: task_answer::content has read_answer, render_answer, the answer digest, and RECORD_LINK_ALIAS (the "❓ record" alias that only filing may write; typed links lose it). questions::lookup::QuestionLookup::record_path is the one test for "filed": the link must reach an existing [[record]] note directly in questions.album. task_block_layout::replace_answer rewrites a bullet in place and keeps its record link. `bob agents requests` has question = null or {state, signer, stamp, digest}, never the text, and stays schema 3. `bob questions` JSON is schema 1. An agent whose name cannot be read is refused (agent_name_invalid / agent_config_invalid), because an unsigned answer means Bryan wrote it.

[2026-12-23T04:56:40Z · bob-cli-13r.1.4] PROPOSED FOLLOW-UP: Restore word-budget headroom in bob-cli docs/reference/configuration.md — the notes.servers section from 0fc71094 took it to 6007 of 6000 words and failed docs-check on master. This phase trimmed a repeated sentence in the questions section, which only just passes, so the next config key will fail it again. No bead tracks this page; bob-cli-zb, bob-cli-wt, and bob-cli-x4 cover the same problem in other repos.

[2026-12-23T04:56:49Z · bob-cli-13r.1.4] Added bob questions (list, -t, answer with -n and -r) and the question object on bob agents requests, which never carries the answer text. Tests cover a stale digest, an edit during the write, a repeated call, an unsigned answer an agent may not replace, every refusal, and the off state. Verified on top of origin/master b1fe3650: cargo fmt --check, just lint, 10961 library tests, 5525 CLI tests, the other 50 test binaries, doctests, just docs-gen, and just docs-check all pass. Also tried by hand on a 4,000-note scratch vault, never the live one: listing takes 2 to 3 s and one answer 0.2 s in a debug build.

## Dependencies

- **Blocks:** [bob-cli-13r.1.11](bob-cli-13r.1.11.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.2](bob-cli-13r.1.2.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.3](bob-cli-13r.1.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13r.1.5](bob-cli-13r.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.4/README.md) | [bob-cli-13r.1.4](bob-cli-13r.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`01b2dac`](https://github.com/bobs-org/bob-cli/commit/01b2dac20d85b96fbe5feced2d82911883eea114) | feat(questions): list questions and answer them from the command line | [bob-cli-13r.1.4](bob-cli-13r.1.4.md) | 2026-12-22 23:58:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.6][1] | Find the plugin twin phase | 1 |
| read-by | [agent:bob-cli-13r.1.11][2] | Prior phase's command line contract | 1 |
| read-by | [agent:bob-cli-13r.1.4][3] | Confirm scope, notes, and later-phase needs before closing | 2 |
| read-by | [agent:bob-cli-13r.1.5][4] | Learn what earlier phases landed and noted | 1 |
| read-by | [agent:bob-cli-13r.1.7][5] | Prior phase notes for capture-answer | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13p.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.11/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.7/README.md

<!-- sase:referenced-by:end -->
