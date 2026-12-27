# Bead: bob-cli-18l — bob-plugins cold wikilink index test misses its 16 ms chunk limit under load

[Bead Pages](../README.md) / bob-cli-18l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 19:21:36 EST

## Description

Proposed by bob-cli-17y.1.4 (note #1, PROPOSED FOLLOW-UP), triaged by the bob-cli-17y.1 land agent. block-id-prompt is untouched by the epic.

The test times each scheduled chunk of a cold `((` index build against a 16 ms budget. On a busy host one chunk can run over, with no change to the code.

bob-cli-kn is related but different: it is about the basename rebuild after the last yield, which this test does not count. If the budget is measured in wall-clock time, measure CPU time or compare against a baseline measured in the same run. Do not simply raise the 16 ms budget.

---

\## Flake report

- **Test:** `scripts/test-block-id-prompt-task-wikilink-index-performance.cjs::cold_build_of_6500_notes_5000_tasks_fits_1.5s_in_chunks_of_at_most_16ms`
- **Repro:** `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-block-id-prompt-task-wikilink-index-performance.cjs`

Failed once in npm run test:perf at load average 35 on athena (worst chunk 21.2 ms against 16 ms), then passed 3 of 3 alone on the same tree. The land agent's run of the whole perf suite at load average 17 passed 74 of 74.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18l: bob-plugins cold wikilink index test misses its 16 ms chunk limit under load [open]"]
```
