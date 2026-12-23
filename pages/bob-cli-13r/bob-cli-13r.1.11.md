# Bead: bob-cli-13r.1.11 — Let agents answer with sase bob answer

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.11` · **Size:** medium
**Created:** 2026-12-22 20:33:28 EST · **Closed:** 2026-12-23 00:57:20 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

agent-answer: add sase bob answer, tell workers to use it, and show a done question bead without an answer as Failed.

## Notes

[2026-12-23T05:57:02Z · bob-cli-13r.1.11] PROPOSED FOLLOW-UP: sase-bob `sase tool run check` stays red on a clean 54fe24c, with the same 14 tests as this phase — already tracked, no new bead needed. bob-cli-126 tracks 8 (test_mirror_tooling v11, 7 redo tests in test_reactions); bob-cli-132 tracks the 6 in test_macro_workflow that read the host sase.yml. Main CI is also red on tests tracked by bob-cli-11q, bob-cli-11p and bob-cli-11a.

[2026-12-23T05:57:08Z · bob-cli-13r.1.11] PROPOSED FOLLOW-UP: regenerate the deployed bob_claim skill copies when question tasks are turned on — src/bob_sase/skills/bob_claim.md now tells claimers to run `sase bob answer` for a question. The copies in chezmoi come from `sase init` and still have the old text. This fits bob-cli-13r.1.12, which updates the hosts; hosts also need this sase-bob commit before questions are switched on.

[2026-12-23T05:57:20Z · bob-cli-13r.1.11] Done in sase-bob (commit lands with this run). `sase bob answer <bead> TEXT [-n] [-e] [-r]` writes the answer through `bob questions answer`, then records a done return that never holds the answer; rerunning after a failed return only records the return. Question beads carry question="true" and give that command, with who runs it, in direct, plan and research modes. Enforced harvest shows a done question with no answer as Failed · no answer and an answered one as Review.

Verified: ruff, ruff format and mypy clean. Unit suite 2181 passed, coverage 90.37%; its 14 failures are identical on clean 54fe24c (bob-cli-126, bob-cli-132), so `sase tool run check` exits 1. e2e with a debug bob from 01b2dac2 in scratch vaults passed, including new tests/e2e/test_questions.py (answer, rerun, redo that replaces by digest, no answer, moved task) and the real-SASE suites. Not run: test_real_sase_gateway.py, which needs a separate sase_gateway build. Tests also cover all three modes and an older bob without the `question` field.

## Dependencies

- **Blocks:** [bob-cli-13r.1.12](bob-cli-13r.1.12.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13r.1.15](bob-cli-13r.1.15.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.4](bob-cli-13r.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.11/README.md) | [bob-cli-13r.1.11](bob-cli-13r.1.11.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13r.1.11][1] | Check notes before closing | 2 |
| read-by | [agent:bob-cli-13r.1.15][2] | Upstream dependency of require-answer: what landed and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.15/README.md

<!-- sase:referenced-by:end -->
