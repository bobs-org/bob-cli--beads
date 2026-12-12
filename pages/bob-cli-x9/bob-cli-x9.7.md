# Bead: bob-cli-x9.7 — Log Recall follows Bob's clock and cache rules

[Bead Pages](../README.md) / [bob-cli-x9](README.md) / bob-cli-x9.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.7` · **Size:** medium
**Created:** 2026-12-12 10:11:58 EST · **Closed:** 2026-12-12 17:37:14 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

## Description

log-recall-clock: cache date-free log facts in the shared vault cache and apply Bob's day after load (bob-cli-ua).

## Notes

[2026-12-12T22:36:58Z · bob-cli-x9.7] PROPOSED FOLLOW-UP: Shared vault cache never removes directories of vaults that no longer exist — athena has 17,477 directories (272 MB) under ~/.cache/bob-cli/vault-cache, mostly temporary test vaults. src/native/vault_cache.rs sweeps only its own stale temp files. Same unbounded growth bob-cli-ua fixed for log-history, but for every namespace.

[2026-12-12T22:37:03Z · bob-cli-x9.7] bench_capture on athena, real vault, base bb2cbef6 vs this change (9 runs, p50/p95 ms): new lane complete-work-log 13.5/16.4 -> 7.3/8.0. No other lane p95 is over +20% (largest complete-hash +16.8%, with p50 +1.4%). complete-wikilink-note p50 is a steady +5 to +9% (691 -> 729 with binary order swapped); it does not call Log Recall, cause not found. An earlier 7-run pass showed dry-run-start p95 +26%; a 25-run rerun gave p50 -1.0%, p95 +12.2%. Direct timing, caches on ext4: keystroke with expired snapshot 65 -> 54, logs list with nothing cached 5646 -> 132. The cold gain comes from ending each marker scan at its list block; it was needed because the shared cache is rebuilt for every Bob build, and the old catalog was not.

[2026-12-12T22:37:14Z · bob-cli-x9.7] Log Recall now caches date-free facts in vault_cache namespace log-recall-facts and applies Bob's day after load. The 30 s keystroke snapshot is tied to Bob's day and the running build, is neither read nor written under BOB_NO_CACHE=1, and is swept after 10 minutes; retired catalog-v*-<hash>.json files are swept by exact name on admitted writes. bob __complete uses the read-only loader. Verified: tests/log_recall_cache.rs 9/9 (8 failed before the fix), log_history unit tests 25/25, just check exit 0, just docs-check passed, no bench_capture lane p95 over +20% in the final run. bob-cli-ua closed.

## Dependencies

- **Depends on:** [bob-cli-x9.6](bob-cli-x9.6.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [bob-cli-x9.8](bob-cli-x9.8.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.7/README.md) | [bob-cli-x9.7](bob-cli-x9.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8633a80`](https://github.com/bobs-org/bob-cli/commit/8633a80566052ba8cdb51679332d36e1008455b4) | fix(logs): follow Bob's clock and cache rules in Log Recall | [bob-cli-x9.7](bob-cli-x9.7.md) | 2026-12-12 17:38:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.7][1] | Confirm the phase closed | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.7/README.md

<!-- sase:referenced-by:end -->
