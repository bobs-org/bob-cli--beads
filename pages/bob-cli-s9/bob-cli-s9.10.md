# Bead: bob-cli-s9.10 — Move the remaining scanning commands onto the shared cache

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.10` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-12-01 08:43:01 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

cache-notes: extend the cache with note-level fact namespaces (frontmatter and roles, project scan, ref rows, gmail receipts, stats task records, capture targets) and migrate every benchmarked scanning command still well above the stat-walk floor.

## Notes

[2026-11-30T16:38:08Z · 1ib--code] GUARD (breakage review): Every note-level cache namespace added here must include the running build identity; a different binary with the same CARGO_PKG_VERSION must not trust its facts. Add a cross-binary test for every consumer. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-11-30T23:28:28Z · bob-cli-s9.10] Planning evidence: freshly fetched origin/master at 9ce353b8 contains dedupe-notes (3906f7d2) but no shared vault_cache implementation or tasks_cache tests. Closed prerequisite bob-cli-s9.9 reports implementation; saved continuation gh_bobs_org__bob_cli-ace_run-bob_cli_s9_9__1-261130_142909 shows its final just check failed (exit 101) with no saved recovery response. Prepared and validated an eight-phase child epic: recover/verify core and baseline, snapshot facts, projects, references, Gmail, stats/periods, capture, and captured reconcile parsing. Child land owns integrated acceptance and closing s9.10 only; no implementation changes or bead status changes in this planning turn.

[2026-12-01T12:35:25Z · bob-cli-s9.10.1.land] PROPOSED FOLLOW-UP: capture-related misses the 50 ms related-lane budget of decisions:similar-tasks-are-a-settled-heads-up (an outer-epic rule; s9.18 owns target-miss triage). Proposed by bob-cli-s9.10.1.7 note #1, consolidated by the bob-cli-s9.10.1 land agent. Mac (Apple M1, 7,628-note vault, installed Dec-1 06:21 build): p95 251.5 ms / median 236.6 ms over 30 runs. athena warm p95 370-389 ms, bypass p95 423-460 ms. The miss predates the cache epic (pre-phase athena binary measured p95 413 ms warm); the cost arrived with the November records/notebook/album-registry target scan plus the done-archive pair census. Warm athena profile: snapshot load 135 ms (walk 28, namespace stat+JSON decode 75, fact rebuild 32), AlbumRegistry::from_snapshot 55 ms, archive pair census 88 ms (tracked by task bob-cli-jg, +1 from this epic), done-archive reads 24 ms, routable-note reads 12 ms, process ~25 ms. Reaching 50 ms needs Bryan to choose between the decision-named in-app index and a task-only related corpus that skips record/notebook/album work while preserving registry warnings; partial trims cannot close a 5x gap.

[2026-12-01T13:32:49Z · bob-cli-s9.10.1.land] PROPOSED FOLLOW-UP: none of the 11 benchmarked interactive scans hit the outer 3× warm-versus-bypass target on the landing release build. Evidence: file:explicit:51c1e2e629f6eb3c9fd1b192 (athena, 5 runs + 2 warmups, private XDG_CACHE_HOME). Named residual cost per command (DATE unset medians, warm vs bypass): gmail 89 vs 228 ms (2.56×; leftover is list assembly above a 34 ms Markdown walk+stat floor); plan 189 vs 268 ms (1.42×; post-load lane/today/urgency); props 487 vs 664 ms (1.36×; 6.9 MB snapshot-facts decode plus overlay/classification); refs 462 vs 609 ms (1.32×; lineage, uniqueness, optional git dates); periods 392 vs 500 ms and stats 402 vs 495 ms (1.27× / 1.23×; 19.8 MB stats-facts decode ~105 ms plus hydrate/homes/journal ~105 ms plus report); walks 381 vs 462 ms (1.21×; review/lane post-load); capture-pomodoros 50.5 vs 54.4 ms (1.08×; already near process+inventory floor — related-lane 50 ms miss remains note #3); projects 111 vs 116 ms (1.05×; near floor); task-reconcile 4425 vs 4678 ms (1.06×; parse is ~5%, the rest is mandatory captured read-set I/O); logs 55 vs 54 ms (specialized log-history cache, out of BOB_NO_CACHE). s9.18 triages these; do not create task beads here.

[2026-12-01T13:43:06Z · bob-cli-s9.10.1.land] Closed bob-cli-s9.10 after child epic bob-cli-s9.10.1 landed the remaining note-level namespaces and migrated every benchmarked scanning command, or justified the leftover with measurements. Namespaces: snapshot-facts, project-facts, ref-note-facts, ref-task-facts, gmail-list-facts, stats-facts, capture readers via those facts, and reconcile-facts on captured bytes. Cross-binary tests exist for every consumer (GUARD note #1). just check passed on the landing tree (0 failed). Combined benches and limitations: file:explicit:51c1e2e629f6eb3c9fd1b192. No command hit the outer 3× warm target; residual costs are on this bead as a PROPOSED FOLLOW-UP for s9.18. epic-symbols empty. Left bob-cli-s9 and bob-cli-s9.18 to their own agents.

## Dependencies

- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.8](bob-cli-s9.8.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.9](bob-cli-s9.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.md) | [bob-cli-s9.10](bob-cli-s9.10.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Identify existing notes and exact guard-note targets from the approved plan | 4 |
| read-by | [agent:bob-cli-s8.8--7][2] | Assess whether the reconcile clock-boundary test flake belongs to this active cache epic | 1 |
| read-by | [agent:gm][3] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s8.8.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
