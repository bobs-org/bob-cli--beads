# Bead: bob-cli-s9.13.1 — Real-Obsidian profiling and plugin performance budgets

[Bead Pages](../README.md) / [bob-cli-s9.13](bob-cli-s9.13.md) / bob-cli-s9.13.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.13](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.md) · **Assignee:** `bob-cli-s9.13.1.land`
**Created:** 2026-11-30 10:34:24 EST
**Plan:** [202611/obsidian\_performance\_harness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/obsidian_performance_harness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/obsidian_performance_harness.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/obsidian_performance_harness.md

<!-- sase:links:end -->

## Description

Measure real Obsidian gestures by plugin on an isolated vault copy, enforce bundle and editor CPU budgets, and publish the baseline needed to complete bob-cli-s9.13.

## Notes

[2026-12-01T01:29:25Z · bob-cli-sa.land] DISCOVERED ISSUE: the synthetic editor-update CPU gate (scripts/test-editor-update-cpu-performance.cjs, added by bob-cli-s9.13.1.2) is load-sensitive and fails on unchanged trees. Proposed by bob-cli-sa.3 (note #2: typing best 2.60 ms vs 2.5 ms; clean base reproduced 2.64 ms). Bob-cli-sa land agent on apollo 2026-12-01 at load average ~15: bob-plugins f488a4c8 failed 3/3 standalone runs (typing best 3.80-3.93 ms CPU vs 2.5 ms budget), then in an interleaved 3-round comparison pre-epic 87f352b5~1 failed 3/3 (2.80, 2.88, 3.89 ms), epic-end ddf02135 failed 1/3 and passed 2/3, f488a4c8 failed 1/3 and passed 2/3. The failure does not track any code change, so the 2.5 ms budget (max baseline x1.25) has too little headroom for shared-host load; consider CPU-time normalization, more samples, or a load-aware budget.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.13.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.13.1.land/README.md) | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.13.1.1--2][1] | Reread parent epic design and remaining child-phase constraints before closing only bob-cli-s9.13.1.1 | 3 |
| read-by | [agent:bob-cli-s9.13.1.2][2] | Need parent epic plan and governing decisions | 1 |
| read-by | [agent:bob-cli-s9.13.1.3--1][3] | Need parent epic DECISIONS and remaining evidence contract | 1 |
| read-by | [agent:bob-cli-sa.land][4] | Check existing notes about the editor-update CPU gate before recording a discovered issue | 2 |
| read-by | [agent:gm.f0][5] | Follow-up risk review: these sub-phases were created after the first report; check for new breakage risk | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.13.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.3.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
