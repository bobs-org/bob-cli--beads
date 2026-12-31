# Bead: bob-cli-1bm — Bring bob's question form, filing and decline under their athena time estimates

[Bead Pages](../README.md) / bob-cli-1bm

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.land/README.md) · **Size:** large
**Created:** 2026-12-31 10:30:31 EST

## Description

Epic bead bob-cli-1az.1 made the question form and filing 3 to 6 times faster, but athena still misses the epic's estimates when one unrelated change is in the note queue. At 10,040 notes (docs/develop/capture-performance.md, "Filing a question"):

- `bob questions file -d`: 198 ms p50 against 150 ms.
- `bob questions file`: 271 ms p50 against 150 ms.
- `bob questions decline -d`: 70 ms p50 against 60 ms. With an empty queue it takes 30 ms, so about 40 ms is folding the conflict journal.

hypnos meets all three estimates except filing (129, 180 and 44 ms).

Phase bob-cli-1az.1.1 sampled the warm form: validating the snapshot cache and folding the conflict journal use most of its CPU. Start with a fresh profile. Look for a way to reuse the folded journal while its files are unchanged.

Keep what the epic kept: the check of every file, and the full projection when a queued change could follow a moved task into the note. Output and written bytes must stay the same.

Proposed by bob-cli-1az.1.1 (note 1) and bob-cli-1az.1.2 (note 2).

---

\## Feature proposal

Reuse the folded conflict journal and validated snapshot between runs, so a warm question form and filing take about 150 ms and a decline preview 60 ms on athena with a change queued.

The epic asked to measure these estimates and explain misses while keeping every guard. Reusing folded journals changes shared conflict and cache code that many commands use.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1bm: Bring bob's question form, filing and decline under their athena time estimates [open]"]
```
