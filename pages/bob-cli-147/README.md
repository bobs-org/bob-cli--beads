# Bead: bob-cli-147 — Tagging one task in a 1,500-task note takes about 1.8 s in capture

[Bead Pages](../README.md) / bob-cli-147

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.land/README.md) · **Size:** large
**Created:** 2026-12-23 04:19:46 EST

## Description

Proposed by `bob-cli-13p.2` (note #2). Measured there on the clean base build `d28bf06f2`; not
measured again by the land agent.

Tagging one stored task (`bob capture -d -- "@work+ship %o:agent"`) takes about 1.8 s in a 172 KB
note of 1,500 tasks, against a 150 ms preview budget. An 11 KB note of 100 tasks takes about
34 ms, so the cost grows faster than the note. The TODO check that `bob-cli-13p` added has no
measurable share of the large case.

The slow step is not known yet. Profile the large case first, then add it to
`scripts/dev/bench_capture` so that it cannot come back unnoticed.

---

\## Bug

- **Location:** `src/native/capture (slow step not known yet)`

In a scratch vault, make a 172 KB note with 1,500 tasks and time `bob capture -d -- "@work+ship %o:agent"`. Compare with a note of 100 tasks.

Previews in very large notes miss the 150 ms budget by more than ten times.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-147: Tagging one task in a 1,500-task note takes about 1.8 s in capture [open]"]
```
