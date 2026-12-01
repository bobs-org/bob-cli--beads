# Bead: bob-cli-s9.9 — Shared incremental vault cache with the Tasks index as first consumer

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.9` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-11-30 14:23:00 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

cache-core: build one content-keyed per-file fact cache in the bob CLI cache directory (stat inventory, fingerprints, racy-entry rule, versioned namespaces, atomic best-effort writes, BOB_NO_CACHE bypass) and move the Tasks index onto it with differential tests proving cached equals uncached.

## Notes

[2026-11-30T16:38:03Z · 1ib--code] GUARD (breakage review): Every cache namespace must fingerprint the running build, so binaries with the same CARGO_PKG_VERSION never trust one another's facts. Prefer current_exe stat identity (size, mtime_ns, inode where available). Add a differential test that writes facts with this binary and proves a copy at another path rebuilds them. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-11-30T19:22:52Z · bob-cli-s9.9] Implemented cache-core: src/native/vault_cache (inventory, envelope, build ID, racy rule, atomic writes, admission), Tasks pure facts + hydration via TaskIndex, ob admission for both lock paths. Tests: vault_cache 7 pass, tasks index 12 pass, ob admission 2 pass, tasks_cache integration 5 pass (cold/warmed/bypass identical, concurrent, lock, build guard). Bench (debug, athena, BOB_DIR=~/bob, 5 samples/2 warmups): warm plan 593ms vs baseline 1371ms (2.3x), walks 3606 vs 4404 (1.2x), reconcile 15891 vs 17235 (1.08x, different scanner, no cache credit); cold plan 2220 vs 1332 (write overhead), bypass plan 1323 (matches baseline). Real vault: 5621 tasks, 660 paths, 8.3MB JSON envelope; strace warm opens 0 .md. Format stays compact JSON (serde_json+sha2); 3x not reached, useful for cache-notes phase. Docs: develop/vault-cache.md + nav + BOB_NO_CACHE in configuration.md. PROPOSED FOLLOW-UP: just docs-check fails on pre-existing broken URL docs/develop/decisions.md:1471 idle-agenda (reproduces on clean base), not caused here.

[2026-11-30T19:23:00Z · bob-cli-s9.9] Verified cache-core: vault_cache + Tasks hydration + admission + docs. Unit (vault_cache 7, tasks 12, ob 2) and integration (tasks_cache 5) all pass. Bench warm plan 593ms vs 1372ms baseline (2.3x), walks 3606 vs 4404, reconcile unchanged (different scanner). Cold overhead documented, bypass matches baseline. Real vault 5621 tasks/660 paths/8.3MB JSON, warm opens 0 .md. Pre-existing docs-check idle-agenda failure recorded as follow-up, does not block.

## Dependencies

- **Blocks:** [bob-cli-s9.10](bob-cli-s9.10.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.12](bob-cli-s9.12.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.7](bob-cli-s9.7.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.9.md) | [bob-cli-s9.9](bob-cli-s9.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check guard-note history immediately before adding plan-required notes | 4 |
| read-by | [agent:bob-cli-s9.10.1.1][2] | Need prior cache-core notes and artifact references to verify and recover the closed prerequisite | 1 |
| read-by | [agent:gm][3] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gm.f0][4] | Follow-up risk review: check worker notes for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
