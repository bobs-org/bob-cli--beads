# Bead: bob-cli-1az.1.1 — Filing reads only what it needs

[Bead Pages](../README.md) / [bob-cli-1az.1](bob-cli-1az.1.md) / bob-cli-1az.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.md) · **Assignee:** `bob-cli-1az.1.1` · **Size:** medium
**Created:** 2026-12-30 14:44:46 EST · **Closed:** 2026-12-31 00:27:57 EST
**Plan:** [202612/fast\_question\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md)

## Description

fast: make bob's question form, filing and !note:id preview several times faster, with no change to what they write or return.

## Notes

[2026-12-31T05:27:43Z · bob-cli-1az.1.1] PROPOSED FOLLOW-UP: Reduce the remaining cost of a warm question form — at 10,040 notes the 197.5 ms form and 270.9 ms filing miss the 150 ms estimate. Snapshot validation and conflict journal folding dominate the sampled form CPU. Preserve per-file checks and the moved-task fallback when investigating reuse.

[2026-12-31T05:27:57Z · bob-cli-1az.1.1] Verified with sase tool run check 69b7b7145bf00fa1453f8f7d3e21d690 (19,042 passed, 6 ignored), just docs-check (449 passed, 1 skipped), and no epic symbols. Full-projection parity tests cover unrelated and same-note changes, moves, held and queued IDs, refusals and retries. Fixed-time A/B matched output and file bytes, including form.roots and minted IDs. Published Athena p50/p95 in docs/develop/capture-performance.md. At 10,040 notes form p50 fell 621 to 198 ms, filing 989 to 271 ms and preview 869 to 599 ms. All eight capture controls passed the 20% p95 gate. Documented the 150 ms estimate misses and moved-task search cost.

## Dependencies

- **Blocks:** [bob-cli-1az.1.2](bob-cli-1az.1.2.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1az.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.1/README.md) | [bob-cli-1az.1.1](bob-cli-1az.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ffaf070`](https://github.com/bobs-org/bob-cli/commit/ffaf0708af8e4ce73563395ff82976a5a0d66e6e) | perf(questions): reuse filing reads and skip unrelated queue searches | [bob-cli-1az.1.1](bob-cli-1az.1.1.md) | 2026-12-31 00:29:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1az.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-1az.1.2][2] | What the previous phase landed | 1 |
| read-by | [agent:bob-cli-1az.1.4][3] | Prior phase notes for the card phase | 2 |
| read-by | [agent:bob-cli-1az.1.7][4] | Check fast phase benchmarks | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.7/README.md

<!-- sase:referenced-by:end -->
