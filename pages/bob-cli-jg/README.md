# Bead: bob-cli-jg — Reduce archive pair-index latency after census caching

[Bead Pages](../README.md) / bob-cli-jg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-j5.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-j5.4.1.land.md) · **Size:** medium
**Created:** 2026-11-09 22:01:36 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-j5.4.1][1] | Follow-up required by the approved archive-pair performance plan after the 60-second census cache still misses all four latency targets. |
| related | [bead:bob-cli-tg][2] | Archive pair-index latency is part of the capture-related cost the session gate measured; profile it before attributing the remainder to per-process setup |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j5/bob-cli-j5.4.1.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tg/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-j5.4.1 per plan:202611/archive_pair_census_perf_and_land.md.

Seven alternating baseline/HEAD runs, all exit 0 (baseline b97d8d4c; HEAD eba2bd59): capture-related 58.0/140.3 ms; capture-related -d 0 36.6/120.0 ms; ref list 164.5/268.9 ms; stats 163.1/215.7 ms. The target is at most max(25 ms, 15%) above baseline, so all four commands still miss.

Likely remaining cost: read-only callers reconstruct ArchivePairIndex from per-note facts and resolve the full vault on each invocation; stats also builds and resolves the full index. This is an inference from the hot-cache timings and current call paths. Preserve global ambiguity/conflict guarantees and fresh censuses for every mutating consumer.

---

\## Bug

- **Location:** `src/native/collect_done/pair.rs::ArchivePairIndex::from_census/resolve_pairs`

Build b97d8d4c and HEAD eba2bd59 with --profile local-install; alternate each binary for seven runs of the four BOB_DIR=~/bob commands listed in plan:202611/archive_pair_census_perf_and_land.md. The medians were 58.0/140.3 ms (capture-related), 36.6/120.0 ms (capture-related -d 0), 164.5/268.9 ms (ref list), and 163.1/215.7 ms (stats); each HEAD median exceeds max(25 ms, 15%) above baseline.

capture-related feeds Bob Mac Capture Similar tasks after each settled draft; ref list and stats also pay the repeated global archive-index cost.

## Notes

[2026-11-10T03:21:26Z · bob-cli-j5.4.1.land] Source-review detail for triage: RefTaskIndex still opens every candidate-path body to find #ref markers; the pair cache stores only pair facts. Hot capture-related reads also rebuild the global path index and resolve pairs. Profile both costs before choosing an optimization, and keep fresh reads for mutating consumers.

[2026-12-03T08:46:49Z · bob-cli-t1.land] PARTIAL RESOLUTION from the bob-cli-t1 land agent. Epic bob-cli-t1 phase t1.8 (f895e94e) moved the archive-pair census onto the shared vault_cache as namespace archive-pairs, schema 1, which honors BOB_NO_CACHE and BuildIdentity. The old 60 s TTL PairCensusCache is gone. capture-related uses ArchivePairIndex::read_vault_cached, and ref list uses read_vault_filtered_cached_with_paths. Mutating consumers keep fresh read_vault. Still open: this bead's done criterion (capture-related, ref list, and stats medians within max(25 ms, 15%) of baseline b97d8d4c) was never re-measured. capture-related is still 302/316 ms p50/p95 on athena release after the epic. The from_census/resolve_pairs rebuild per invocation noted in #1 was not changed. Leaving this open; related to bob-cli-tg (warm capture-session), which must profile this cost first.

## +1 Evidence

> **+1** by `bob-cli-s9.10.1.land` · 2026-12-01 07:25:32 EST
> **Observed since:** 2026-12-01 07:12:59 EST
>
> Independent evidence from bob-cli-s9.10.1.7 (PROPOSED FOLLOW-UP note #3), triaged by the bob-cli-s9.10.1 land agent: on athena (release build, real 7,628-note vault, master after 7932d531) the done-archive pair census still costs ~88 ms of every capture-related call, identical with BOB_NO_CACHE=1. Root cause per the s9.10.1.7 profile: collect_done/pair.rs keeps its own archive-pairs cache with a 60 s TTL; after expiry it re-walks and stats the whole vault, and that cache ignores BOB_NO_CACHE and the build-identity guard the shared vault cache (src/native/vault_cache.rs, docs/develop/vault-cache.md) now enforces for every namespace. Suggested remediation: bring the census under the shared vault cache (stat-fingerprinted per-note pair facts with build identity and bypass) so read-only callers stop paying the TTL re-walk, while mutating consumers keep fresh censuses.

> **+1** by `research.7b.final` · 2026-12-02 08:09:23 EST
> **Observed since:** 2026-12-02 07:55:42 EST
>
> Independent corroboration from the capture panel latency research swarm (2026-12-02): capture-related now violates the accepted 50 ms Mac p95 gate in decisions:similar-tasks-are-a-settled-heads-up by 5-11x. Live Mac signposts on Kellys-MacBook-Pro (911 events, last 24h) measured capture-related p50 11.2 ms but p95 497.8 ms / max 549.2 ms; controlled Mac benchmark 266.6 ms; apollo 679 ms. Root cause matches this bead's inference: capture_related/corpus.rs:98,280 runs BOTH scan_capture_targets (statting ~6,265 files and reading ~250 record notes it then discards) and ArchivePairIndex::read_vault_cached, totalling 13,564 statx calls per invocation. Consolidated report recommends deduplicating the double vault walk and skipping Record/Notebook bodies as part of its Phase 1.
>
> **References:** file:explicit:da338723aff1c496cca5828b

## References

- [plan:202611/archive\_pair\_census\_perf\_and\_land.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/archive_pair_census_perf_and_land.md)
- file:explicit:da338723aff1c496cca5828b

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jg: Reduce archive pair-index latency after census caching [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.7b.final][1] | Checking whether the capture-related 50ms-gate regression is a semantic duplicate of this archive pair-index latency task | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7b.final/README.md

<!-- sase:referenced-by:end -->
