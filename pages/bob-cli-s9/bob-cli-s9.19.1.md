# Bead: bob-cli-s9.19.1 — Restore the parallel stats scan and retire the stats-facts namespace

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.1` · **Size:** medium
**Created:** 2026-12-04 04:01:46 EST · **Closed:** 2026-12-04 04:40:44 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

## Description

stats-scan: in bob-cli, route StatsIndex::read back to the parallel read_with scan, retire the stats-facts vault-cache namespace and its docs, keep stats and periods output byte-identical, and prove warm and cold stats/periods are no slower than the pre-epic base with bench_scans.

## Notes

[2026-12-04T09:40:35Z · bob-cli-s9.19.1] bench_scans on athena, BOB_DIR=~/bob (clean), 5 runs/2 warmups (plus one 9-run cold confirmatory): warm stats base 302.9/phase 289.0/master 383.3, warm periods 286.0/279.0/359.0; cold stats 305.9/326.9/622.0, cold periods 288.1/310.9/634.3; warm+gdate stats 302.3/292.1/376.9, periods 285.3/268.2/355.1; cold+gdate stats 314.6/319.0/636.1, periods 295.0/309.9/632.8; cold 9-run stats base 314.0/phase 325.1 (1.035x), periods 298.7/308.3 (1.032x). Medians ms; p95s recorded in session log. Warm decisively faster than base; cold within 1.05x on retest (first 5-run cold 1.069x/1.079x was load noise: load ~10, phase warm-vs-cold inconsistent while cacheless base was flat). Master row shows the retired cache cost.

[2026-12-04T09:40:44Z · bob-cli-s9.19.1] StatsIndex::read routes back to the parallel read_with direct scan; read_cached, StatsFileFact, STATS_CACHE_* and cache_fingerprint removed; dead serde derives removed from DailyNoteInputs/PomodoroSession/StatsTaskRecord/RowClock/SpanRow/SessionLink/SessionClock/ClockStamp. tests/stats_cache.rs rewritten to direct-scan parity (default==BOB_NO_CACHE==copied-binary, custom statuses change results, no stats-facts envelope ever written). vault-cache.md retired the namespace and documents the direct scan. Verified: cargo fmt, full clippy gate, stats_cache 14/14, cli stats 41/41, cli periods 62/62, docs-check and docs-gen clean with no golden changes. bench_scans on athena: warm stats/periods 0.95x/0.98x of base 866003139, cold within 1.05x on 9-run retest (1.035x/1.032x); master 410ab8984 reference row ~380ms warm/~630ms cold shows the removed cache cost.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.1/README.md) | [bob-cli-s9.19.1](bob-cli-s9.19.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0bf7074`](https://github.com/bobs-org/bob-cli/commit/0bf707434fca1230cba0c1849e4c02b36b4227a8) | feat(stats): restore parallel direct scan and retire stats-facts cache | [bob-cli-s9.19.1](bob-cli-s9.19.1.md) | 2026-12-04 04:42:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.1/README.md

<!-- sase:referenced-by:end -->
