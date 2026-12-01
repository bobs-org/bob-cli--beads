# Bead: bob-cli-s9.10.1 — Finish the shared vault cache and migrate remaining note scanners

[Bead Pages](../README.md) / [bob-cli-s9.10](bob-cli-s9.10.md) / bob-cli-s9.10.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.md) · **Assignee:** `bob-cli-s9.10.1.land`
**Created:** 2026-11-30 18:29:59 EST · **Closed:** 2026-12-01 08:43:01 EST
**Plan:** [202611/remaining\_note\_caches.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/remaining_note_caches.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:51c1e2e629f6eb3c9fd1b192 | attached via sase artifact create --bead |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md

<!-- sase:links:end -->

## Description

Complete bob-cli-s9.10 with verified incremental note consumers, unchanged outputs, and measured warm latency improvements.

## Notes

[2026-12-01T12:35:39Z · bob-cli-s9.10.1.land] LAND TRIAGE (bob-cli-s9.10.1 land agent) of every child PROPOSED FOLLOW-UP: (1) s9.10.1.1 #2 clean-base failures: declined, already resolved on master 7932d531. The unused BTreeSet in moved_tests.rs was removed by 883e4d53; the two docs tests were repaired/renamed by 8f6d648e (test_every_capture_token_has_a_literal_query_at_its_heading passes; the README contract test is now test_readme_table_matches_contract_index_snapshot). just check passed: 13,851 passed, 0 failed, 6 ignored. (2) s9.10.1.7 #1 capture-related misses the 50 ms related-lane budget: not caused by this epic (it predates it); routed to the active outer epic as a PROPOSED FOLLOW-UP note on bob-cli-s9.10 for s9.18 triage, because the budget is an outer-epic rule and it needs Bryan's decision. (3) s9.10.1.7 #2 task-link completion rescans every note: genuinely new, so created task bob-cli-sl (feature, large, ready). (4) s9.10.1.7 #3 done-archive pair census outside the shared cache: semantic duplicate of bob-cli-jg; recorded +1 with the new evidence. (5) s9.10.1.7 #4 warm envelopes are re-serialized only to prove they are unchanged: caused by this epic's vault_cache loaders, so it stays epic work in the remaining-work tale. (6) s9.10.1.8 #1 completion::vault::completion_is_read_only: declined, resolved by c207dda5/d3bb205c/1d05649c; it passes in the just check run. (7) s9.10.1.8 #2 gmail_list_cache clippy dead code: declined, resolved by d3bb205c; workspace clippy with --all-targets passes in just check.

[2026-12-01T13:43:01Z · bob-cli-s9.10.1.land] Landed bob-cli-s9.10.1. Eight namespaces are on master and consumed by the remaining scanners: tasks, snapshot-facts (schema 2), project-facts, ref-note-facts, ref-task-facts, gmail-list-facts, stats-facts, reconcile-facts. Phase commits include 4585fac7, 3a7d4ab3, 68f96b62, fe35c8d7, 4454c239, 9f1db05d, d15e0a6d, e7d91c19, ac7ebee9, 05944905, 7932d531, plus this tale's vault_cache envelope-change tracking (serialize/persist only when identity changes), the completed stats-facts matrix in tests/stats_cache.rs (14 tests, including periods poison/parity and the copied-binary comment), and docs/develop/vault-cache.md covering all eight namespaces, loader variants, completion read-only, and measured limitations.

Parity: cargo test --lib vault_cache (13), all eight tests/*_cache.rs suites, native stats (248) and periods (101) lib tests, CLI stats/periods (102), then just check (0 failed; lib 8562 passed, 6 ignored). Cross-binary invalidation remains in each consumer suite. Vault Git porcelain was empty before and after the read-only benches.

Measurements: file:explicit:51c1e2e629f6eb3c9fd1b192. Athena release build, private XDG_CACHE_HOME, 5 runs + 2 warmups. Warm vs bypass never hit 3×; gmail is closest at 2.56× (89 vs 228 ms). stats-facts is 19.8 MB; warm stats decode ~105 ms and hydrate/homes/journal ~105 ms. Reconcile parse is ~5% of dry-run. Capture-related 50 ms miss, task-link completion (bob-cli-sl), and archive pair census (bob-cli-jg) stay as previously triaged on note #1. Target misses are a consolidated PROPOSED FOLLOW-UP on bob-cli-s9.10 for s9.18. epic-symbols empty for this epic. No just symvision recipe in the justfile.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.land.md) | [bob-cli-s9.10.1](bob-cli-s9.10.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`35522a4`](https://github.com/bobs-org/bob-cli/commit/35522a4ebaf9b26a72bcba5222b04bbbf5c90b01) | perf(cache): skip unchanged envelope rewrites and finish stats coverage | [bob-cli-s9.10.1](bob-cli-s9.10.1.md) | 2026-12-01 08:44:53 EST |
| bob-cli--plans | [`bob-cli--plans@a4635b3`](https://github.com/bobs-org/bob-cli--plans/commit/a4635b35e0c3ed40ce9d0a1b0cfc73e39fcde2fe) | docs(plan): mark remaining\_note\_caches done after s9.10.1 landing | [bob-cli-s9.10.1](bob-cli-s9.10.1.md) | 2026-12-01 08:45:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.8--7][1] | Assess whether the reconcile clock-boundary test flake belongs to this cache epic | 1 |
| read-by | [agent:bob-cli-s9.10.1.2][2] | Need parent epic scope for snapshot-facts work | 1 |
| read-by | [agent:bob-cli-s9.10.1.3][3] | Need parent epic DECISIONS that govern project-facts | 2 |
| read-by | [agent:bob-cli-s9.10.1.5][4] | Need parent epic scope and design | 1 |
| read-by | [agent:bob-cli-s9.10.1.6--1][5] | Need the parent epic's governing decisions and acceptance requirements for this phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s8.8.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.6.md

<!-- sase:referenced-by:end -->
