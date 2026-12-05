# Bead: bob-cli-s9.19.7.1 — Attribute every idle Long Task to a sanitized subsystem bucket in the profiler

[Bead Pages](../README.md) / [bob-cli-s9.19.7](bob-cli-s9.19.7.md) / bob-cli-s9.19.7.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1k4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1k4.md) · **Assignee:** `bob-cli-s9.19.7.1` · **Size:** medium
**Created:** 2026-12-05 06:25:32 EST · **Closed:** 2026-12-05 06:49:22 EST
**Plan:** [202612/s9\_closeout.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_closeout.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:2a1f082d9ab46f82b28ba1e9 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

lane-attribution: in bob-plugins, extend the Obsidian profiler's --lane-trace so each idle-window Long Task gets a sanitized owner/function bucket from the CPU samples inside its interval, and matched repeat comparisons report per-bucket counts for both builds, with alignment and sanitization tests.

## Notes

[2026-12-05T11:49:22Z · bob-cli-s9.19.7.1] lane-attribution done in bob-plugins. Support buckets each idle Long Task to sanitized owner/function with explicit profile-clock alignment (tolerance 2000ms, half-open intervals); freshness memo lands in bob-ledger-tools buckets (top-three: freshnessBuildMemo/freshnessInlineFields/freshnessTaskInputSnapshot). Repeat comparison records per-bucket medians plus excess. Verified: npm test 11303 unit + 47 perf pass, npm run validate pass, npm run docs:check pass. Live paired diagnostic on athena (fixture 2026-12-03, 70s idle, Obsidian 1.15.1): candidate 20 idle Long Tasks, 11 lane-attributed (freshness-status-bar), buckets populated; control (coordinator removed) 2 idle Long Tasks, trace unavailable, buckets populated; both clocks aligned. Sanitized per-bucket table: file:explicit:2a1f082d9ab46f82b28ba1e9. Scratch control worktree removed; bob plugins sync up to date.

## Dependencies

- **Blocks:** [bob-cli-s9.19.7.2](bob-cli-s9.19.7.2.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.1/README.md) | [bob-cli-s9.19.7.1](bob-cli-s9.19.7.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@2c0b411`](https://github.com/bobs-org/bob-plugins/commit/2c0b411a2d3c12bfd19b7db4f97327f862646f48) | feat(perf): attribute idle Long Tasks to sanitized subsystem buckets | [bob-cli-s9.19.7.1](bob-cli-s9.19.7.1.md) | 2026-12-05 06:50:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-s9.19.7.2][2] | Need lane-attribution diagnostic protocol and scratch-control method to reuse for freshness-slicing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.2/README.md

<!-- sase:referenced-by:end -->
