# Bead: bob-cli-176 — bob-plugins perf: 'task TODO marks cost one text check per document version' misses its time budget on apollo

[Bead Pages](../README.md) / bob-cli-176

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** large
**Created:** 2026-12-25 19:22:55 EST

## Description

Proposed by bob-cli-16l.1.4 (note #3); relayed and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it. The land agent did not rerun it.

It compares wall-clock milliseconds per edit with `TEXT_CHECK_BUDGET_MS`. Same file and probably the same kind of cause as bob-cli-w5, but another test and another budget. Do not just raise the budget.

---

\## Flake report

- **Test:** `scripts/test-editor-update-cpu-performance.cjs::task_TODO_marks_cost_one_text_check_per_document_version_in_a_note_without_a_marker`
- **Repro:** `node --test --test-name-pattern="task TODO marks cost one text check" scripts/test-editor-update-cpu-performance.cjs`

2026-12-25 on apollo: alone, it failed 1 of 3 runs on clean cbb0885b and 0 of 3 with the phase's change. It also failed once in a full test:perf run (64 passed, 2 failed). Later full perf runs by bob-cli-16l.1.6 and .7 did not hit it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-176: bob-plugins perf: 'task TODO marks cost one text check per document version' misses its time budget on apollo [open]"]
```
