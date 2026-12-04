# Bead: bob-cli-s9.18 — Before/after acceptance and follow-up triage

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.18

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.18` · **Size:** small
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-12-04 03:18:29 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:00ca4858749a729504962b97 | attached via sase artifact create --bead |
| related | file:explicit:0e37496a9a3c1194ff9dea7d | attached via sase artifact create --bead |
| related | file:explicit:80d3aec8279e153b3409e7a3 | attached via sase artifact create --bead |
| related | file:explicit:9461c779fdc904873f2f2a4b | attached via sase artifact create --bead |
| related | file:explicit:afe813cee6e73d4de09ca7d6 | attached via sase artifact create --bead |
| related | file:explicit:c2a6ee699dc4cee07bfa8883 | attached via sase artifact create --bead |
| related | file:explicit:ea5acd6dc9c165ce77a154a8 | attached via sase artifact create --bead |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

acceptance: rerun the CLI benchmark (released binary vs master build) and the Obsidian harness against their baselines, confirm the vault settings survived Mac Obsidian, and record follow-ups, including whether the deferred daemon option's reopen condition is met.

## Notes

[2026-11-30T16:38:26Z · 1ib--code] GUARD (breakage review): Acceptance must verify the private per-binary bench cache, the s9.5 precheck optional-lock and status compare-and-skip guards, effective SSH keepalives for both hosts, the unmodified tick_time_boundaries regression, s9.14 catch-up and s9.16 stale-cache fallback tests, and Dataview pills matching Bryan's restore decision. Record each result and note the two s9.4 items still awaiting Bryan. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-12-04T08:17:06Z · bob-cli-s9.18] ACCEPTANCE RESULTS (2026-12-03/04, athena and Mac).
Full report: file:explicit:00ca4858749a729504962b97.
Obsidian evidence: matrix file:explicit:9461c779fdc904873f2f2a4b (+json c2a6ee699dc4cee07bfa8883); background file:explicit:ea5acd6dc9c165ce77a154a8 (+json 0e37496a9a3c1194ff9dea7d); attribution afe813cee6e73d4de09ca7d6 and 80d3aec8279e153b3409e7a3.

CLI, athena, warm. Median/p95 ms, 5 runs + 2 warmups, private per-binary cache, release builds. Columns: s9 base 866003139 -> master 410ab8984 (speedup); DATE=gdate speedup; cold (first-use) speedup.
| cmd | warm base -> master | gdate | cold |
| --- | ---: | ---: | ---: |
| plan | 428/447 -> 174/176 (2.47x) | 2.65x | 1.22x |
| walks | 460/467 -> 378/387 (1.22x) | 1.25x | 0.85x |
| stats | 286/297 -> 378/383 (0.76x) | 0.75x | 0.46x |
| periods | 274/280 -> 371/376 (0.74x) | 0.74x | 0.45x |
| refs | 556/570 -> 502/511 (1.11x) | 1.21x | 0.71x |
| props | 844/858 -> 456/464 (1.85x) | 1.89x | 1.46x |
| projects | 200/209 -> 107/114 (1.87x) | 3.72x | 1.28x |
| gmail | 229/235 -> 84/87 (2.71x) | 2.88x | 0.82x |
| capture-pomodoros | 126/130 -> 117/117 (1.09x) | 1.14x | 0.96x |
| task-reconcile | 4821/4937 -> 3568/3626 (1.35x) | 1.35x | 1.31x |
| logs | 54/54 -> 47/48 (1.16x) | 1.08x | 1.00x |
Released v0.6.0 (c833be004) matches the s9 base except capture-pomodoros, which was 34 ms. That regression predates the epic.

CLI, Mac (installed d1418cf1), warm vs the s9.1 Mac baseline:
- plan 465 -> 120 (3.9x); gmail 311 -> 60 (5.2x); projects 248 -> 95 (2.6x); props 771 -> 312 (2.5x)
- walks 434 -> 296 (1.5x); task-reconcile 3651 -> 2545 (1.4x); refs 553 -> 411 (1.35x)
- stats 289 -> 252; periods 249 -> 231; capture-pomodoros 115 -> 116; logs 45 -> 41

Obsidian, matched snapshot, plugins 4518975a (perf-harness first-artifact source) -> 426ff11b, all-enabled medians:
- open_today 2060 -> 759 ms; walk 2227 -> 1756; dependency_edit 3572 -> 2424 (p95 7942 -> 4775)
- type 41.8 -> 24.2; save 97.5 -> 55.6; close_task 2156 -> 2148 (flat); switch_note 470 -> 508 (noise band)
- Renderer reload with Bob plugins 61.8 s -> 4.6 s; metadata-index wait 135 s -> 89 s
- Third-party-only control swings -89% to +531%, so read p95s and single-digit changes as noise.
Idle (s9.14 baseline e192201 -> HEAD): longTaskCount 10 -> 25, longTaskTotalMs 1211 -> 2799, idleCpu bob-ledger-tools -37%.

GUARDS: all pass.
- Bench uses a private per-binary XDG_CACHE_HOME. test_bench_scans 9/9, and the real ~/.cache/bob-cli survived the --cold runs.
- Precheck runs with GIT_OPTIONAL_LOCKS=0. vault_sync_no_work_precheck_does_not_refresh_git_index passes.
- Compare-and-skip: no_work_status_write_skips_a_changed_snapshot and vault_sync_rechecks_worktree_changes_after_precheck pass.
- ssh -G shows serveraliveinterval 15, serveralivecountmax 2, connecttimeout 10 for github.com and github-bob, on athena and the Mac.
- tests/cli/tick_time_boundaries.rs is unmodified since c68e4970e and passes.
- The s9.14 hide-before-midnight catch-up test and the s9.16 content-only/stale-metadata fallback tests pass (4 files, 111/111).
- Dataview prettyRenderInlineFieldsInLivePreview is true on both hosts, matching dataview_pills=restore (vault f51f8381a).

VAULT SETTINGS: since d73fd76ca, only that commit and athena's f51f8381a (the pills restore) touched the 7 files. Every s9.4 key holds on athena and the Mac (vault HEAD 654d10f27, no uncommitted edits). The Mac bob-copy-chips leftover is gone.

STILL WAITING ON BRYAN (s9.4):
- Keep or undo the Excluded-files list.
- The 738 KB mail note mail/2025/250625_external_missed_appointment.md (still 738,296 bytes).
- Dataview is still 0.5.68.

[2026-12-04T08:17:33Z · bob-cli-s9.18] PROPOSED FOLLOW-UP: Win back warm stats/periods. 68f96b62b (s9.10.1.6 stats-facts cache) made them about 1.3x slower than before the epic: athena warm stats 286 -> 378 ms and periods 274 -> 371 ms. With BOB_NO_CACHE=1, master runs stats 486 / periods 477 ms against base 291 / 271. A bisect probe (release builds, cache bypassed, median of 6) gives stats 321 -> 518 ms and periods 306 -> 503 ms across 68f96b62b^ -> 68f96b62b. s9.10 note #4 names the cost: a 19.8 MB stats-facts decode (~105 ms) plus hydrate/homes/journal (~105 ms). Fix the fact path, or route stats/periods back to the direct scan, until warm beats the pre-epic ~290 ms. Evidence: file:explicit:00ca4858749a729504962b97.

[2026-12-04T08:17:37Z · bob-cli-s9.18] PROPOSED FOLLOW-UP: Cut the vault-cache first-use penalty. With an empty private cache, master runs slower than the pre-epic s9 base: walks 473 -> 558 ms (0.85x), stats 302 -> 651 (0.46x), periods 280 -> 620 (0.45x), refs 578 -> 815 (0.71x), gmail 232 -> 282 (0.82x). Mac cold: stats 518, periods 518, refs 871 ms. Namespaces key on BuildIdentity, so every bob install, including the daily train, pays this once per command on first use. Options: write the envelope off the response path, or start from the previous build's facts when the schema is unchanged. Evidence: file:explicit:00ca4858749a729504962b97.

[2026-12-04T08:17:42Z · bob-cli-s9.18] PROPOSED FOLLOW-UP: Scans that missed the epic goal (several times faster when warm). Warm master vs the s9 base on athena: walks 1.22x, refs 1.11x, task-reconcile 1.35x, capture-pomodoros 1.09x, logs 1.16x (stats/periods regressed; separate note). Only projects with DATE=gdate (3.72x) reached 3x on athena. On the Mac, against the s9.1 baseline, plan 3.9x and gmail 5.2x reached it; walks 1.5x, refs 1.35x, reconcile 1.4x, stats 1.15x, periods 1.08x, capture-pomodoros 0.99x did not. s9.10 note #4 already names the residual cost per command; s9.10's note #3 floor still governs capture-pomodoros. Evidence: file:explicit:00ca4858749a729504962b97.

[2026-12-04T08:17:46Z · bob-cli-s9.18] PROPOSED FOLLOW-UP: capture-related still misses the frozen Mac p95 budget of 50 ms (decisions:capture-keystrokes-have-latency-budgets; decisions:similar-tasks-are-a-settled-heads-up). Re-measured 2026-12-04 on the Mac (installed d1418cf1, 30 runs after 2 warmups, vault unchanged): median 224 ms, p95 243 ms. athena master 410ab8984: median 300 ms, p95 320 ms. bob-cli-t1.8 (closed) recorded an athena p95 of 312 ms and left the Mac p95 to acceptance; this is that number. Under that decision's reopen clause, a vault-scale lane still misses its budget. Per-process spawn is not the cost: capture-parse runs 8.4 ms on the Mac. Needs Bryan: an in-app related index, a task-only corpus, or an approved slower lane.

[2026-12-04T08:17:51Z · bob-cli-s9.18] PROPOSED FOLLOW-UP: Time-slice the s9.14.1.6 burst coordinator. Matched 5+5 background profiles (fixture 2026-12-03, Obsidian 1.15.1, bob 410ab8984) attribute the whole idle Long Task rise to it. b39442f3 -> e29f61e4, which contains only ad97cd12/68ff92c7/56117a70/e29f61e4: longTaskCount 9 -> 26, longTaskTotalMs 1163 -> 3077, idleCpu bob-ledger-tools -37%. Controls: 7f8543e7 -> 85c49bff (s9.14.1.1-.5) 9 -> 9; e192201 -> HEAD 10 -> 25. longTaskMaxMs is unchanged (~390 ms). This confirms epic note #7's hypothesis: maximum-deferral flushes run every queued lane in one task. Fix: yield between lanes in flushQueued (bob-ledger-tools src/169-plugin-burst-refresh.js) to keep the CPU win without merging work into >50 ms tasks. Evidence: file:explicit:80d3aec8279e153b3409e7a3, file:explicit:afe813cee6e73d4de09ca7d6, file:explicit:ea5acd6dc9c165ce77a154a8.

[2026-12-04T08:17:55Z · bob-cli-s9.18] PROPOSED FOLLOW-UP: Check two gesture CPU shifts in the matched matrix (4518975a -> 426ff11b, all-enabled, totals over the samples; file:explicit:9461c779fdc904873f2f2a4b). (1) close_task: task-status-cycler self time 115 -> 3334 ms while bob-ledger-tools fell 4807 -> 1254 ms. The median is flat at ~2150 ms with a ~2.1 s floor in both builds, so the work moved into the cycler's gesture path. (2) walk: bob-navigation-hotkeys 33 -> 860 ms, core 864 -> 2846 ms, dataview 35 -> 233 ms, while the median improved 2227 -> 1756 ms and Long Tasks rose 30 -> 42. Profile both paths for avoidable synchronous work.

[2026-12-04T08:18:00Z · bob-cli-s9.18] PROPOSED FOLLOW-UP: none for the deferred daemon. The reopen condition of decisions:mac-capture-is-a-thin-client (Mac spawn latency breaks live preview) is not met. Mac spawn-bound preview calls: capture-parse 8.4 ms and capture --dry-run 9.1 ms median (p95 9.5 / 9.2). The remaining interactive cost is in-process vault scanning, not spawn: capture-complete 95-131 ms, capture-related 224 ms. The cache and algorithm follow-ups address that cost; a daemon would only change the transport.

[2026-12-04T08:18:04Z · bob-cli-s9.18] PROPOSED FOLLOW-UP: none for untracking _generated/. None of the 1,195 vault commits since 2026-11-27 touch _generated/ (all commits together: +43,790/-6,675 lines), so sync churn does not show up and the deferred 15b item stays deferred.

[2026-12-04T08:18:08Z · bob-cli-s9.18] PROPOSED FOLLOW-UP: Bryan decisions still open from s9.4 (s9_breakage_guards out-of-scope items). (1) Keep or undo the Excluded-files list: old_lib/, _generated/, _meta/migration/, done/, ref_history/, _conflicts/. It is live and unreverted on both hosts. (2) The 738,296-byte mail/2025/250625_external_missed_appointment.md: split or quarantine it. It is still present. (3) Dataview is still 0.5.68, which ignores excludedFolders (s9.4 note #2 upgrade follow-up).

[2026-12-04T08:18:29Z · bob-cli-s9.18] Acceptance measured and r

… and 1023 more characters

## Dependencies

- **Depends on:** [bob-cli-s9.1](bob-cli-s9.1.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.10](bob-cli-s9.10.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.11](bob-cli-s9.11.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.12](bob-cli-s9.12.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.13](bob-cli-s9.13.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.14](bob-cli-s9.14.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.15](bob-cli-s9.15.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.16](bob-cli-s9.16.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.17](bob-cli-s9.17.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.2](bob-cli-s9.2.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.3](bob-cli-s9.3.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.4](bob-cli-s9.4.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.5](bob-cli-s9.5.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.6](bob-cli-s9.6.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.7](bob-cli-s9.7.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.8](bob-cli-s9.8.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.9](bob-cli-s9.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.18](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.18/README.md) | [bob-cli-s9.18](bob-cli-s9.18.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check which plan-required guard notes are still missing | 4 |
| read-by | [agent:bob-cli-s9.19.3.1.2][2] | Find the Obsidian executable and bob binary used for s9.18 profiler runs | 1 |
| read-by | [agent:gm][3] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gp--code][4] | Check whether this active epic child owns the generated decision URL failure or lint failures | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.md

<!-- sase:referenced-by:end -->
