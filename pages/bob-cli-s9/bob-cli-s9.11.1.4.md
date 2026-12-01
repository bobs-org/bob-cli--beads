# Bead: bob-cli-s9.11.1.4 — Verify the contract and measure lock-hold improvements

[Bead Pages](../README.md) / [bob-cli-s9.11.1](bob-cli-s9.11.1.md) / bob-cli-s9.11.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.11.md) · **Assignee:** `bob-cli-s9.11.1.4` · **Size:** medium
**Created:** 2026-11-30 11:20:23 EST · **Closed:** 2026-11-30 14:14:17 EST
**Plan:** [202611/reconcile\_lock.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/reconcile_lock.md)

## Description

acceptance: complete race and CLI coverage, update locking and retry documentation, compare baseline and final binaries on isolated fixtures, record athena median and p95 timings, and run the required repository gates.

## Notes

[2026-11-30T19:14:17Z · bob-cli-s9.11.1.4] Acceptance done. Coverage: added live-write lock-timing CLI test (attempts=1, waited=0 on uncontended write) and fixed the alias-JSON idempotency test to normalize lock timings instead of byte-comparing them (held_ms 1-vs-2 flake). Docs: rewrote Guard Rails (plan/quiet-wait outside lock; validate incl. no-ops under lock; release before budget enrichment), Retries (150ms lock polling vs full-backoff rebuild), Output lock object, tick tasks detail lock summary, and --retry-timeout help; just docs-gen + docs-check pass. Benchmarks on athena, release profile, SHAs 36a3ef60 vs 38efd17d, isolated git fixtures restored per sample, 20 samples + 3 warmup, warm private caches. Median/p95 held ms: write 90.8/123.2 to 52.1/77.6 (JSON 48/75); no-op 43.8/57.5 to 4.3/4.3 (JSON 1/1); structural 2s-quiet 2077/2102 to 66.8/76.2 (JSON 62/73) with wall unchanged. Contended 2s holder: final waited 2030/2101, 18/19 probes, release-to-acquire 46/115ms (150ms poll); baseline waited ~4836, acquire ~2894 (full-backoff replan). Dry-run end-to-end 40.9/68.3 to 15.5/17.8 per bench_scans, corroborated by harness 54.1/70.2 to 13.9/15.5; that delta spans the whole epic incl. scan-dedup, not the lock move alone. Gates: cargo fmt ok; just check (fmt+clippy+full suite) green. Two timing-sensitive lib tests flaked under benchmark load and pass isolated and in just check. No scripts/ changes. Raw JSONs: /tmp/acceptance_measure.json, /tmp/acceptance_bench.json.

## Dependencies

- **Depends on:** [bob-cli-s9.11.1.3](bob-cli-s9.11.1.3.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.11.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.11.1.4/README.md) | [bob-cli-s9.11.1.4](bob-cli-s9.11.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`94dcc0d`](https://github.com/bobs-org/bob-cli/commit/94dcc0dc0f28f1ea54967da51d5451c36c2f18cc) | feat(task): add task status hooks with retry and sync coverage and docs | [bob-cli-s9.11.1.4](bob-cli-s9.11.1.4.md) | 2026-11-30 14:15:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.11.1.4][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.11.1.4/README.md

<!-- sase:referenced-by:end -->
