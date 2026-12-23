# Bead: bob-cli-13r.1.15 — Require an answer on question beads

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.15

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.15` · **Size:** small
**Created:** 2026-12-22 20:33:30 EST · **Closed:** 2026-12-23 04:02:54 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

require-answer: mark new question beads in sase-bob and send the receipt with each answer, so a done close without one is refused.

## Notes

[2026-12-23T09:02:25Z · bob-cli-13r.1.15] PROPOSED FOLLOW-UP: hosts need sase 485c1d4aa4 with sase-core c0cf2675 before the answer requirement takes effect — the sase installed on athena has no close_requires_answer or --answer-digest yet, so new question beads there stay unstamped and harvest is the only guard. The bob_claim skill text changed again too, so regenerate the chezmoi copies (same step as the follow-up on bob-cli-13r.1.11).

[2026-12-23T09:02:33Z · bob-cli-13r.1.15] PROPOSED FOLLOW-UP: a question bead stays open after Bryan answers it himself — if the worker already ended with a done return and no receipt, harvest moves the note to Review but does not close the bead. Harvest could record the digest bob reports as the receipt and close it.

[2026-12-23T09:02:41Z · bob-cli-13r.1.15] PROPOSED FOLLOW-UP: sase-bob `sase tool run check` is still red with 14 tests that fail the same way on clean 68e4516 — already tracked by bob-cli-126 (8) and bob-cli-132 (6), no new bead needed.

[2026-12-23T09:02:54Z · bob-cli-13r.1.15] Done in sase-bob (commit lands with this run). New question beads are created with close_requires_answer when the installed sase has it, and sase bob answer sends the answer's digest as the receipt; an older sase gets the same return without it. Existing beads are unchanged. Because a refused close leaves the bead open, harvest now judges such a bead like a closed one: Failed · no answer, then Review once answered. Verified against source sase 485c1d4aa4 and core c0cf2675: the real sase bead close exits 2 without an answer and closes after answer_bead, partial and declined returns close, and a delegated close is withheld with a note until answered. ruff, format and mypy clean. Unit suite 2206 passed, coverage 90.38%; its 14 failures are identical on clean 68e4516 (bob-cli-126, bob-cli-132), so sase tool run check exits 1. e2e: 86 passed with a debug bob from 238b9d85d. Not run: test_real_sase_gateway.py, which needs a separate sase_gateway build.

## Dependencies

- **Depends on:** [bob-cli-13r.1.11](bob-cli-13r.1.11.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.14](bob-cli-13r.1.14.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.15](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.15/README.md) | [bob-cli-13r.1.15](bob-cli-13r.1.15.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13r.1.11][1] | Neighbor phase scope | 1 |
| read-by | [agent:bob-cli-13r.1.15][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.15/README.md

<!-- sase:referenced-by:end -->
