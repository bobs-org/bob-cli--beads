# Bead: bob-cli-t1.15.1 — Fix t1's clippy sites, cache-sweep regressions, and the request-cache leak

[Bead Pages](../README.md) / [bob-cli-t1.15](bob-cli-t1.15.md) / bob-cli-t1.15.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.land.md) · **Assignee:** `bob-cli-t1.15.1` · **Size:** medium
**Created:** 2026-12-03 03:54:30 EST · **Closed:** 2026-12-03 04:58:14 EST
**Plan:** [202612/capture\_latency\_land\_repairs.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_latency_land_repairs.md)

## Description

bob-repair: in bob-cli, fix the five clippy-gate errors t1.4/t1.6 introduced, the two cache-sweep tests t1.4 broke, and the per-thread request caches t1.5 added. Those caches outlive the capture batch and break prose extract/inline. Keep every t1 counter guard and byte-identity test green.

## Notes

[2026-12-03T09:57:49Z · bob-cli-t1.15.1] Lane cost A/B on athena (`BOB_DIR=~/bob`), release `/tmp/bob-pre-repair` (SHA d962ee6a) vs `/tmp/bob-repair` (this tree). Live vault has no `2026/20261203.md`; dry-run-start needs a daily, so both binaries ran with `BOB_DAY_FILE=~/bob/2026/20261202.md`. Vault git status stayed clean. Payload bytes identical on every requested lane.

Official `scripts/dev/bench_capture -r 5 -w 3 --json` runs each binary against its own seeded private cache (sequential). Cheap lanes (`complete-hash`/`complete-eq`/`parse-typed`) look ~2× on that schedule because the second private copytree is cold; `dry-run-link` post p95 was one 332 ms outlier (p50 84 vs 68). Full JSON: attached.

Fair interleaved A/B (same private cache, alternate pre/post per sample, bench_capture invoke/argv, warmup 2, runs 5):

| lane | pre p95 ms | post p95 ms | delta | bytes |
| parse-plain | 6.5 | 7.2 | +10.4% | 178 |
| parse-typed | 8.7 | 9.0 | +3.4% | 338 |
| parse-link | 7.7 | 6.6 | -13.6% | 300 |
| complete-hash | 10.4 | 9.7 | -6.6% | 2674 |
| complete-eq | 9.7 | 10.6 | +9.5% | 2499 |
| complete-amp | 342.2 | 343.8 | +0.5% | 2441750 |
| complete-tilde | 347.0 | 347.5 | +0.1% | 2552977 |
| dry-run-plain | 10.2 | 10.5 | +3.8% | 894 |
| dry-run-routed | 12.3 | 15.9 | +29.1% (one 15.9 outlier; p50 11.4 vs 11.7) | 880 |
| dry-run-typed | 20.3 | 20.4 | +0.2% | 1298 |
| dry-run-start | 20.8 | 20.4 | -2.0% | 1745 |
| dry-run-link | 73.4 | 74.2 | +1.0% | 1904 |
| parse-after-commit | 6.8 | 7.0 | +3.3% | 178 |

No p95 regression above 20% on the interleaved comparison except dry-run-routed's single outlier. Drafts: start `=chore`, typed `#build buy milk`, link `@cash:sell-more-stocks`. 🔒 bob-repair-bench.json

[2026-12-03T09:57:53Z · bob-cli-t1.15.1] PROPOSED FOLLOW-UP: 9 areas CLI tests fail on clean HEAD d962ee6a (area_root_missing / missing root.md goldens) — already tracked by bob-cli-t6.8.1; not a t1 regression.

[2026-12-03T09:57:57Z · bob-cli-t1.15.1] just check remaining (non-t1 only): clippy bob-cli-tf at capture_language/clip_placement.rs:489 and capture/pomodoro_close.rs:368/:385; 9 tests/cli/areas.rs failures on clean HEAD (bob-cli-t6.8.1); docs-check word-budget on configuration.md, json-outputs.md, bob-navigation-hotkeys.md, vault-format.md (known, not trimmed). just lint showed no bob-cli-sb env.rs/ob.rs hits. Lib tests 8832 passed. python3 -B scripts/dev/test_bench_capture.py passed. just docs-gen ok. t1 clippy sites gone. Theme/relation/drawer/prose/preview_context guards green.

[2026-12-03T09:58:14Z · bob-cli-t1.15.1] Verified: five t1 clippy sites gone (just lint leftover is bob-cli-tf only); RequestScope gates the three request caches with nested/outside/after-batch tests; unchanged theme TTL sweep writes none of catalog-v1/completion-v1/known-keys-v1; cold empty relation+drawer caches persist; both prose tests pass; preview_context counters still ≤1; payload-identical A/B on requested lanes (interleaved p95 within 20% except one dry-run-routed outlier); test_bench_capture.py pass; docs-gen ok; docs-check only pre-existing word-budget. 9 areas CLI failures reproduce on clean d962ee6a (bob-cli-t6.8.1).

## Attachments

- 🔒 bob-repair-bench.json · application/json · 23.9238 KiB (private attachment)

## Dependencies

- **Blocks:** [bob-cli-t1.15.3](bob-cli-t1.15.3.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.15.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.1/README.md) | [bob-cli-t1.15.1](bob-cli-t1.15.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1157a30`](https://github.com/bobs-org/bob-cli/commit/1157a309c14da32d28fa49c36afd1bbfedcc56ba) | fix(capture): scope request caches and repair t1 sweep regressions | [bob-cli-t1.15.1](bob-cli-t1.15.1.md) | 2026-12-03 04:59:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.15.1][1] | Need the rest of the phase description, notes, and design file path | 4 |
| read-by | [agent:bob-cli-t1.15.3][2] | Check what bob-repair landed for mac-accept baseline | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.3/README.md

<!-- sase:referenced-by:end -->
