# Bead: bob-cli-17i — sase-bob e2e: a question closed without an answer, and two completion cases, never reach failed

[Bead Pages](../README.md) / bob-cli-17i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** large
**Created:** 2026-12-26 04:47:37 EST

## Description

Proposed by `bob-cli-16u.1.1` (note 2), `.9` (note 3), `.11` (note 5) and `.13` (note 3), and triaged by the bob-cli-16u.1 land agent. This is in the sase-bob repository.

With a current debug or installed bob and source sase, these end-to-end tests expect a failed card, but the request stays launched, running or queued:

- `tests/e2e/test_questions.py::test_a_question_closed_without_an_answer_fails_then_recovers`, both cases. The agent note stays `running` instead of `failed` with the reason `no answer`.
- `tests/e2e/test_real_sase_completion.py`: the failed finalizer with a return, and the legacy completion switch.

They fail the same way on 20bbfc9, before the epic began. The cause is not known. It may be the tests' fake host verdict or harvest itself, and if it is harvest, a question that is closed without an answer leaves a card that says Running for good. CI does not run the e2e lane.

Not part of this: the authority tests that lack a `name` on their runtime stub (fixed when bob-cli-16u.1 lands) and the research and capture tests (bob-cli-127).

---

\## CI failure

- **Node:** `tests/e2e/test_questions.py::test_a_question_closed_without_an_answer_fails_then_recovers`

Both cases fail on every run, on 20bbfc9, 880bed8 and ad88d43 alike, with an installed and with a debug bob.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17i: sase-bob e2e: a question closed without an answer, and two completion cases, never reach failed [open]"]
```
