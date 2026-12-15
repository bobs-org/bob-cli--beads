# Bead: bob-cli-s9 — Make Bob operations in Obsidian fast on the 8 GB MacBook

[Bead Pages](../README.md) / bob-cli-s9

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.land`
**Created:** 2026-11-30 10:22:03 EST · **Closed:** 2026-12-07 11:33:15 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/bob_obsidian_mac_latency.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 25 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md

<!-- sase:links:end -->

## Description

Bob gestures in Obsidian on the MacBook stop paying for full-vault rescans, ungated plugin refreshes, subprocess storms, and lock waits: scanning bob commands run several times faster when the cache is warm, one save or note switch no longer triggers whole-vault work, the renderer stays within enforced performance budgets, and background sync and tick no longer hold the shared lock while idle.

## Notes

[2026-11-30T16:38:30Z · 1ib--code] DISCOVERED ISSUE: s9.1 bench_scans --cold currently removes the caller's real ~/.cache/bob-cli, which holds live Bob CLI state. This breakage-guard tale gives each binary a private cache and tests that user caches survive; no s9.1 follow-up is needed unless that repair finds another failure. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-11-30T16:38:35Z · 1ib--code] DISCOVERED ISSUE: s9.5's precheck invokes Git with optional locks enabled, so git status can refresh or lock the shared index during another writer's cycle. This breakage-guard tale runs only the precheck with GIT_OPTIONAL_LOCKS=0; no s9.5 follow-up is needed unless verification finds another failure. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-11-30T16:38:39Z · 1ib--code] DISCOVERED ISSUE: s9.5's no-work status writer can clear a pending task-loss record written after the precheck snapshot. This breakage-guard tale uses compare-and-skip and falls through to the locked cycle when status changed; no s9.5 follow-up is needed unless verification finds another failure. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-11-30T16:38:44Z · 1ib--code] DISCOVERED ISSUE: s9.3 added GitHub SSH multiplexing without keepalives, so a dead TCP path can stall every call through the shared master. This breakage-guard tale adds bounded keepalives and connection timeout to the shared host block; no s9.3 follow-up is needed unless verification finds another failure. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-12-02T05:00:09Z · bob-cli-s9.16.1.land] DISCOVERED ISSUE (from bob-cli-s9.16.1 landing; proposed by bob-cli-s9.16.1.1 note #4): the obsidian-perf Markdown summary's operations table is broken. scripts/obsidian-perf.cjs (renderMarkdown, about line 2166 on bob-plugins 7f8543e7) pushes an empty string right after the '| --- | ---: |' separator row, so GFM renders an empty table followed by the operation rows as loose text. Present since 1669f4aa (phase bob-cli-s9.13.1.1) and visible in published reports such as file:explicit:8216570c53c06cbbbaa2e5f4; JSON reports are unaffected. Fix: drop the trailing empty string and add a table-shape assertion for renderMarkdown in scripts/test-obsidian-perf.cjs. It matters for bob-cli-s9.18 before/after acceptance, which publishes these summaries. /sase_new_task search and the one-week sweep found no duplicate; no new task created.

[2026-12-02T05:00:20Z · bob-cli-s9.16.1.land] DISCOVERED ISSUE (from bob-cli-s9.16.1 landing; proposed by bob-cli-s9.16.1.6 note #2): bob-docs lint warns that the bob-plugins page docs/develop/validation.md (mounted as docs/develop/plugins/validation.md) is over the 8000-word develop/ budget at 8548 words. s9 profiler phases grew it: plain word counts are 8311 before 362aa667 (s9.16.1.1), 8586 at 03c68bbe^, 8819 at 03c68bbe, and 8928 at 7f8543e7 (dd116906 and 027874c0 also added text). It is a warning, not a docs-check failure. Fix: split the Obsidian profiler section into its own develop page. /sase_new_task search found no duplicate (bob-cli-nv was a URL gate); no new task created.

[2026-12-02T09:26:15Z · bob-cli-s9.14.1.land] DISCOVERED ISSUE: idle Long Tasks rose in the matched 5+5 background profile, baseline bob-plugins e192201 vs final a6fad5cd (fixture 2026-12-02, Obsidian 1.15.1, Bob 0.6.0): longTaskCount median 10 -> 27 (p95 11 -> 28) and longTaskTotalMs 1133 -> 3129, while idleCpu:bob-ledger-tools fell 40.22% (27138.854 -> 16224.298 ms). Proposed by bob-cli-s9.14.1.7 note #4; triaged by the bob-cli-s9.14.1 land agent. Attribution is open: the window spans s9.14.1 runtime phases and the interleaved s9.15/s9.16 editor and warm-candidate commits. Leading hypothesis from source review: the s9.14.1.6 burst coordinator (bob-ledger-tools src/169-plugin-burst-refresh.js) stays active while a fresh profile indexes 7,728 files, and every 2 s maximum-deferral flush runs all queued refresh lanes synchronously in one task, trading many short tasks for fewer long ones. To check it, run the existing repeat driver with --plugin-root/--compare-plugin-root against 7f8543e7 (all sibling changes, no s9.14.1 runtime) and 85c49bff (before the burst coordinator). If the coordinator is the cause, time-slice flushQueued across macrotasks. Evidence: file:explicit:0559841eb81f2f1827dc1de1 (comparison MD) and file:explicit:d8a6346ebaffed387b073e68 (comparison JSON). Routed to s9 acceptance (bob-cli-s9.18), which reruns the Obsidian harness against baselines.

[2026-12-02T20:50:33Z · 1j8--code] DISCOVERED ISSUE (fixed): s9.14.1.5's 85c49bff stored global timers on a plain object, Blink threw 'Illegal invocation', and the Command Mode status-bar chip stopped appearing (sequences: late, frozen clock, stuck settle). Fix is in the bob-plugins working tree (plugins/bob-command-mode/src/090-plugin.js, uncommitted): fallback host now wraps globals as plain-function calls, timer arming warns once instead of throwing, and onload's trailing sync is guarded. New e2e: scripts/obsidian-command-mode-status-chip-e2e.cjs (fails pre-fix with 'status chip timer host throws', passes post-fix on athena). The s9 profiling harness measures CPU, not chip visibility, which is why acceptance missed it.

[2026-12-03T22:40:48Z · bob-cli-tu.land] DISCOVERED ISSUE: Landing triage forwards bob-cli-tu.4 PROPOSED FOLLOW-UP #1 (9275-word docs budget warning). The source is bob-plugins docs/develop/validation.md, mounted as develop/plugins/validation.md, not an authored bob-cli page. Independent checkout review at 86b12ac3 counts 10056 whitespace words (not the exact docs-linter metric); tools/docs/bob_docs/lint.py still sets the develop budget to 8000 at warning severity. Recent profiler/editor commits grew this page; this corroborates existing s9 note #6 and its proposed split. No duplicate task was created after same-type/all-type searches and recent-task sweep.

[2026-12-04T06:54:29Z · bob-cli-tz.land] DISCOVERED ISSUE (from bob-cli-tz.land, triaging bob-cli-tz.1 PROPOSED FOLLOW-UP #2): bob-plugins scripts/test-editor-update-cpu-performance.cjs 'expanded editor workload registers and paints migrated renderer families' fails its cursorAndScroll ceiling (34.5 ms/op, line 601, calibrated by bob-cli-s9.15.1 in 0dd1fe9a) on apollo (16 CPUs, node v24.15.0, load ~4-5). A/B on the same host: pre-tz commit 7cec2b94 best 35.14 / 37.23 ms/op, HEAD c553787a best 35.44 / 35.87 ms/op, so the album-tracks commits do not move it; the 1.25x headroom over the 27.31 ms calibration sample is too tight for apollo under normal agent load. test-ledger-tools-nav-groups-tree-performance.cjs (the other tz.1-reported perf failure) now passes 2/2 at HEAD.

[2026-12-04T08:56:30Z · bob-cli-s9.land] LANDING TRIAGE (bob-cli-s9.land, 2026-12-04). Every PROPOSED FOLLOW-UP and DISCOVERED ISSUE on the epic and its 18 phases, with outcome:

New tasks (not caused by the epic):
- bob-cli-u8 (feature, large): walks/refs/task-reconcile/capture-pomodoros/logs missed the several-times-faster warm goal (s9.18 #5, s9.10 #4).
- bob-cli-u9 (feature, large): Mac no-change refs full scan ~171 s every six hours (s9.12 #3).
- bob-cli-ua (bug, medium): Log Recall cache stores today-clamped facts keyed by mtime/size, reads Local::now, ignores BOB_NO_CACHE, never sweeps catalogs (landing integration review).
- bob-cli-ub (feature, medium): Dataview 0.5.68 ignores excludedFolders (s9.4 #2, s9.18 #11).

Corroborated duplicate: capture-related misses its 50 ms budget (s9.18 #6/#9, s9.10 #3) -> +1 on bob-cli-tg with the Mac p95 243 ms and spawn-is-not-the-cost evidence.

Closed as fixed: bob-cli-sb (collapsible_if in env.rs/ob.rs from s9.1/s9.11; also s9.7 and s9.8 follow-ups). just lint exits 0 at b931016d6.

Already resolved on master (no action): epic #1-#4 guard tale (c68e4970e, acceptance re-verified all guards); epic #5 perf Markdown table (bob-plugins cdba25d6 plus a contiguity assertion); epic #6/#9 validation.md budget (now 7,938 words after the editor-performance.md split; bob-cli just docs-check passes with no budget warnings); epic #8 Command Mode chip (bob-plugins 8655c7f0); s9.2 #1 decisions.md drift (s9.13 landing docs:check passed); s9.6 #1 Mac bob-copy-chips leftover (s9.18 confirmed gone); s9.9 #2 idle-agenda link (ba7339f2); s9.12 #4 reference word caps (93784f454; docs-check passes); s9.12 #5 unused BTreeSet import (gone). s9.6 #2 meetings time-bomb test stays with bob-cli-s7.

Declined, with reasons:
- s9.18 #4 cold-cache first-use penalty: the epic did cause it, but it is the documented one-time cost of the build-keyed cache (docs/develop/vault-cache.md). It is paid once per command per installed build. The worst cases (stats 0.46x, periods 0.45x) go away with the stats/periods fix below. Of the two proposed remedies, reusing the previous build's facts contradicts the s9.9/s9.10 GUARD that binaries never trust each other's facts, and writing off the response path would add a detached writer that the subprocess model does not have.
- s9.18 #8 close_task/walk CPU attribution shifts: medians are flat (close_task ~2150 ms) or better (walk 2227 -> 1756). The cycler shift is the s9.16 move of dependency work into the warm-candidate path. The harness's third-party-only control swings -89%..+531%. The remaining plugin phase re-profiles after the burst-coordinator fix and records any walk Long Task excess that is left.
- s9.12 #2 rebase tick gates on the vault_cache inventory: vault_cache::inventory returns paths only, while the gate needs full stat identity (inode/ctime/mode), done/ inclusion, and album-tracks pruning, so rebasing removes no syscalls.
- s9.3 #1 github.com multiplexing noise: kept as epic wor

… and 5163 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-s9.1](bob-cli-s9.1.md) | Scan benchmark harness and the DATE=gdate clock fix | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-s9.10](bob-cli-s9.10.md) | Move the remaining scanning commands onto the shared cache | ✓ closed | large | 2026-11-30 | 0 | 0 |
| [bob-cli-s9.11](bob-cli-s9.11.md) | Shrink reconcile's lock window and make lock waits observable | ✓ closed | large | 2026-11-30 | 0 | 0 |
| [bob-cli-s9.12](bob-cli-s9.12.md) | Dirty-input gates for no-change tick steps | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-s9.13](bob-cli-s9.13.md) | Real-Obsidian profiling harness and plugin performance budgets | ✓ closed | large | 2026-11-30 | 0 | 0 |
| [bob-cli-s9.14](bob-cli-s9.14.md) | Plugin startup and background work | ✓ closed | large | 2026-11-30 | 0 | 0 |
| [bob-cli-s9.15](bob-cli-s9.15.md) | Editor hot path in the Bob plugins | ✓ closed | large | 2026-11-30 | 0 | 0 |
| [bob-cli-s9.16](bob-cli-s9.16.md) | Dependency gestures and the freshness memo | ✓ closed | large | 2026-11-30 | 0 | 0 |
| [bob-cli-s9.17](bob-cli-s9.17.md) | Lazy hidden-panel walk refresh in Mac Capture | ✓ closed | medium | 2026-11-30 | 1 | 2 |
| [bob-cli-s9.18](bob-cli-s9.18.md) | Before/after acceptance and follow-up triage | ✓ closed | small | 2026-11-30 | 0 | 0 |
| [bob-cli-s9.2](bob-cli-s9.2.md) | Gate the Gmail receipt refresh and scope the Find-panel observer | ✓ closed | medium | 2026-11-30 | 1 | 2 |
| [bob-cli-s9.3](bob-cli-s9.3.md) | Mac dotfiles for sync cadence, Hammerspoon, and SSH multiplexing | ✓ closed | small | 2026-11-30 | 1 | 2 |
| [bob-cli-s9.4](bob-cli-s9.4.md) | Audit and apply Obsidian indexer settings in the vault | ✓ closed | medium | 2026-11-30 | 0 | 0 |
| [bob-cli-s9.5](bob-cli-s9.5.md) | Lock-free vault-sync precheck and vault git tuning | ✓ closed | medium | 2026-11-30 | 1 | 2 |
| [bob-cli-s9.6](bob-cli-s9.6.md) | Retirement step for renamed or removed Bob plugins | ✓ closed | medium | 2026-11-30 | 1 | 2 |
| [bob-cli-s9.7](bob-cli-s9.7.md) | One task index per command and aligned task-index exclusions | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-s9.8](bob-cli-s9.8.md) | Remove repeated note scans in props, ref list, and gmail list | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-s9.9](bob-cli-s9.9.md) | Shared incremental vault cache with the Tasks index as first consumer | ✓ closed | large | 2026-11-30 | 1 | 0 |

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.1.md) | [bob-cli-s9.1](bob-cli-s9.1.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.10.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.1/README.md) | [bob-cli-s9.10.1.1](bob-cli-s9.10.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.10.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.2/README.md) | [bob-cli-s9.10.1.2](bob-cli-s9.10.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.10.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.3/README.md) | [bob-cli-s9.10.1.3](bob-cli-s9.10.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.10.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.4.md) | [bob-cli-s9.10.1.4](bob-cli-s9.10.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.10.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.5/README.md) | [bob-cli-s9.10.1.5](bob-cli-s9.10.1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.10.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.6.md) | [bob-cli-s9.10.1.6](bob-cli-s9.10.1.6.md) | 6 |
| [bbugyi200.athena.bob-cli-s9.10.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.7/README.md) | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 4 |
| [bbugyi200.athena.bob-cli-s9.10.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.8/README.md) | [bob-cli-s9.10.1.8](bob-cli-s9.10.1.8.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.land.md) | [bob-cli-s9.10.1](bob-cli-s9.10.1.md) | 2 |
| [bbugyi200.athena.bob-cli-s9.11.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.11.1.1/README.md) | [bob-cli-s9.11.1.1](bob-cli-s9.11.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.11.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.11.1.2/README.md) | [bob-cli-s9.11.1.2](bob-cli-s9.11.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.11.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.11.1.3.md) | [bob-cli-s9.11.1.3](bob-cli-s9.11.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.11.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.11.1.4/README.md) | [bob-cli-s9.11.1.4](bob-cli-s9.11.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.11.1.land.md) | [bob-cli-s9.11.1](bob-cli-s9.11.1.md) | 2 |
| [bbugyi200.athena.bob-cli-s9.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.12.md) | [bob-cli-s9.12](bob-cli-s9.12.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.13.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.1.md) | [bob-cli-s9.13.1.1](bob-cli-s9.13.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.13.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.13.1.2/README.md) | [bob-cli-s9.13.1.2](bob-cli-s9.13.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.13.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.3.md) | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 7 |
| [bbugyi200.athena.bob-cli-s9.13.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md) | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 16 |
| [bbugyi200.athena.bob-cli-s9.14.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.1.md) | [bob-cli-s9.14.1.1](bob-cli-s9.14.1.1.md) | 2 |
| [bbugyi200.athena.bob-cli-s9.14.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.2/README.md) | [bob-cli-s9.14.1.2](bob-cli-s9.14.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.14.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.3/README.md) | [bob-cli-s9.14.1.3](bob-cli-s9.14.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.14.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.4/README.md) | [bob-cli-s9.14.1.4](bob-cli-s9.14.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.14.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.5/README.md) | [bob-cli-s9.14.1.5](bob-cli-s9.14.1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.14.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.6.md) | [bob-cli-s9.14.1.6](bob-cli-s9.14.1.6.md) | 4 |
| [bbugyi200.athena.bob-cli-s9.14.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.7.md) | [bob-cli-s9.14.1.7](bob-cli-s9.14.1.7.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.14.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.land.md) | [bob-cli-s9.14.1](bob-cli-s9.14.1.md) | 2 |
| [bbugyi200.athena.bob-cli-s9.15.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.1.md) | [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.2/README.md) | [bob-cli-s9.15.1.2](bob-cli-s9.15.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.3/README.md) | [bob-cli-s9.15.1.3](bob-cli-s9.15.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.4/README.md) | [bob-cli-s9.15.1.4](bob-cli-s9.15.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.5/README.md) | [bob-cli-s9.15.1.5](bob-cli-s9.15.1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.6/README.md) | [bob-cli-s9.15.1.6](bob-cli-s9.15.1.6.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.7/README.md) | [bob-cli-s9.15.1.7](bob-cli-s9.15.1.7.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8/README.md) | [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) | 4 |
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.1.md) | [bob-cli-s9.15.1.8.1.1](bob-cli-s9.15.1.8.1.1.md) | 2 |
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.2.md) | [bob-cli-s9.15.1.8.1.2](bob-cli-s9.15.1.8.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.3.md) | [bob-cli-s9.15.1.8.1.3](bob-cli-s9.15.1.8.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.1.md) | [bob-cli-s9.15.1.8.1.5.1](bob-cli-s9.15.1.8.1.5.1.md) | 3 |
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.4/README.md) | [bob-cli-s9.15.1.8.1.5.4](bob-cli-s9.15.1.8.1.5.4.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md) | [bob-cli-s9.15.1.8.1.5](bob-cli-s9.15.1.8.1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.land/README.md) | [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) | 7 |
| [bbugyi200.athena.bob-cli-s9.15.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.land.md) | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 10 |
| [bbugyi200.athena.bob-cli-s9.16.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.1.md) | [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) | 3 |
| [bbugyi200.athena.bob-cli-s9.16.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.2/README.md) | [bob-cli-s9.16.1.2](bob-cli-s9.16.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.16.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.3/README.md) | [bob-cli-s9.16.1.3](bob-cli-s9.16.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.16.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.4.md) | [bob-cli-s9.16.1.4](bob-cli-s9.16.1.4.md) | 2 |
| [bbugyi200.athena.bob-cli-s9.16.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.5/README.md) | [bob-cli-s9.16.1.5](bob-cli-s9.16.1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-s9.16.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.6.md) | [bob-cli-s9.16.1.6](bob-cli-s9.16.1.6.md) | 1 |

… and 24 more agents

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`580e9b9`](https://github.com/bobs-org/bob-cli/commit/580e9b9c43375a633f1eb07cb366130a869cb1ca) | feat(decisions): record lazy hidden-panel walk refresh on show | [bob-cli-s9.17](bob-cli-s9.17.md) | 2026-11-30 10:38:23 EST |
| bob-mac-capture | [`bob-mac-capture@0f81b5c`](https://github.com/bobs-org/bob-mac-capture/commit/0f81b5ccf60ff15577ae695f7e7287dc2acf2a68) | feat(capture): refresh hidden walk marks lazily on show | [bob-cli-s9.17](bob-cli-s9.17.md) | 2026-11-30 10:39:00 EST |
| chezmoi | [`chezmoi@7480755`](https://github.com/bbugyi200/dotfiles/commit/748075559141730e6f6a64a317649bbad7ed225e) | feat(mac-sync): add reload support and SSH multiplexing | [bob-cli-s9.3](bob-cli-s9.3.md) | 2026-11-30 10:46:25 EST |
| bob-cli | [`2bdc826`](https://github.com/bobs-org/bob-cli/commit/2bdc8265af18d1bbad6d96fefaf97be8409f5732) | feat(vault-sync): avoid the maintenance lock when current | [bob-cli-s9.5](bob-cli-s9.5.md) | 2026-11-30 10:49:20 EST |
| bob-cli | [`8ab7f02`](https://github.com/bobs-org/bob-cli/commit/8ab7f0282a0837f26becc7f1d967ede1a97c5281) | docs(mail-link-marks): note the minute freshness window for activation revalidation | [bob-cli-s9.2](bob-cli-s9.2.md) | 2026-11-30 10:53:23 EST |
| bob-plugins | [`bob-plugins@443f9e7`](https://github.com/bobs-org/bob-plugins/commit/443f9e7eb707265dbdf9086780b55600b2a7dfa6) | feat(mail-observer): gate gmail receipt refresh and scope the Find-panel observer | [bob-cli-s9.2](bob-cli-s9.2.md) | 2026-11-30 10:54:04 EST |
| bob-cli | [`9c30068`](https://github.com/bobs-org/bob-cli/commit/9c300684af088a0ed6d5edb65f4267c4651d5d1b) | fix(vault-sync): satisfy precheck clippy lint | [bob-cli-s9.5](bob-cli-s9.5.md) | 2026-11-30 10:58:09 EST |
| bob-plugins | [`bob-plugins@3494568`](https://github.com/bobs-org/bob-plugins/commit/349456833baf38284905495c3263cbeb93cfde46) | feat(perf): enforce plugin bundle ceilings and synthetic editor-update CPU budgets | [bob-cli-s9.13.1.2](bob-cli-s9.13.1.2.md) | 2026-11-30 10:59:35 EST |
| bob-cli | [`36a3ef6`](https://github.com/bobs-org/bob-cli/commit/36a3ef602e99cebb892e783978c714ddb69f93a6) | perf(scans): benchmark read-only commands and cache clock setup | [bob-cli-s9.1](bob-cli-s9.1.md) | 2026-11-30 11:03:43 EST |
| chezmoi | [`chezmoi@2d83acd`](https://github.com/bbugyi200/dotfiles/commit/2d83acdd6cc292f2e2f7803136ac04b224e8b2b2) | fix(mac-sync): harden ping handoff, bob task env, and SSH multiplexing | [bob-cli-s9.3](bob-cli-s9.3.md) | 2026-11-30 11:22:18 EST |
| bob-cli | [`84f1793`](https://github.com/bobs-org/bob-cli/commit/84f1793ac31687fa8417a268647ca0813a28ec43) | feat(plugins): retire stamped leftover plugin folders on sync | [bob-cli-s9.6](bob-cli-s9.6.md) | 2026-11-30 11:29:47 EST |
| bob-plugins | [`bob-plugins@749e4ee`](https://github.com/bobs-org/bob-plugins/commit/749e4eee5cf29f9498e24e155ee8aaa167f453a6) | feat(plugins): list bob-copy-chips in retired-plugins.json | [bob-cli-s9.6](bob-cli-s9.6.md) | 2026-11-30 11:30:37 EST |
| bob-cli | [`b0df92e`](https://github.com/bobs-org/bob-cli/commit/b0df92e7df8ea1a06837c38a0025f708945a556f) | feat(lock): instrument maintenance lock and unify polling | [bob-cli-s9.11.1.1](bob-cli-s9.11.1.1.md) | 2026-11-30 11:52:48 EST |
| bob-cli | [`ef21a37`](https://github.com/bobs-org/bob-cli/commit/ef21a372d8b259938da53bdfc59714b08067d38e) | feat(reconcile): consume complete captured read set for planning | [bob-cli-s9.11.1.2](bob-cli-s9.11.1.2.md) | 2026-11-30 12:28:09 EST |
| bob-cli | [`f8781f6`](https://github.com/bobs-org/bob-cli/commit/f8781f64fe45ef9b973d1fa1a5e5f3add88fab06) | perf!: dedupe vault scans for plan lanes and projects list | [bob-cli-s9.7](bob-cli-s9.7.md) | 2026-11-30 12:49:24 EST |
| bob-cli | [`3906f7d`](https://github.com/bobs-org/bob-cli/commit/3906f7d2168d1c44ec64679e5c784504f9248d36) | perf(scans): deduplicate reads across list commands | [bob-cli-s9.8](bob-cli-s9.8.md) | 2026-11-30 12:49:35 EST |
| bob-plugins | [`bob-plugins@1669f4a`](https://github.com/bobs-org/bob-plugins/commit/1669f4aad128c2cda3cb636ac9a9a0c32f033467) | feat(obsidian-perf): add private real-Obsidian gesture profiler | [bob-cli-s9.13.1.1](bob-cli-s9.13.1.1.md) | 2026-11-30 12:56:00 EST |
| bob-plugins | [`bob-plugins@96266be`](https://github.com/bobs-org/bob-plugins/commit/96266bed05facb7625966627e78c9856a621d16d) | feat(obsidian-perf): document profiler and raise live-vault bounds | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 13:10:12 EST |
| bob-cli | [`38efd17`](https://github.com/bobs-org/bob-cli/commit/38efd17dcdf2ac64793c8999b2d3048669340a1c) | feat(reconcile): plan outside the lock and poll contention | [bob-cli-s9.11.1.3](bob-cli-s9.11.1.3.md) | 2026-11-30 13:26:08 EST |
| bob-plugins | [`bob-plugins@c63e409`](https://github.com/bobs-org/bob-plugins/commit/c63e409560da3ddfb2a9cd258773b0ec79960ad3) | fix(obsidian-perf): focus live-vault notes below property cards | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 13:26:59 EST |
| bob-plugins | [`bob-plugins@ca85e2e`](https://github.com/bobs-org/bob-plugins/commit/ca85e2e7a7c66ba367a76e4ad6cb0f4e6d8446f1) | fix(obsidian-perf): wait for cross-file review-walk landings | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 13:43:42 EST |
| bob-plugins | [`bob-plugins@be7e1be`](https://github.com/bobs-org/bob-plugins/commit/be7e1bebd2397d2bef58136e14cefdc455247fa8) | fix(obsidian-perf): accept Tasks dataview close without #task | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 14:11:27 EST |
| bob-cli | [`94dcc0d`](https://github.com/bobs-org/bob-cli/commit/94dcc0dc0f28f1ea54967da51d5451c36c2f18cc) | feat(task): add task status hooks with retry and sync coverage and docs | [bob-cli-s9.11.1.4](bob-cli-s9.11.1.4.md) | 2026-11-30 14:15:25 EST |
| bob-plugins | [`bob-plugins@0f49f06`](https://github.com/bobs-org/bob-plugins/commit/0f49f0663da1178cf276a89f7b791f3a4ffd0861) | fix(obsidian-perf): open notes into a markdown leaf | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 14:33:31 EST |
| bob-plugins | [`bob-plugins@fcc76fb`](https://github.com/bobs-org/bob-plugins/commit/fcc76fb865f253084bcada4697803df410839a11) | fix(obsidian-perf): open notes without blocking on CDP keys | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 14:44:55 EST |
| bob-cli | [`883e4d5`](https://github.com/bobs-org/bob-cli/commit/883e4d53166273515ace48d4c75d625bf1a32a4d) | fix(reconcile): freeze snapshot membership and restore retry wait diagnostics | [bob-cli-s9.11.1](bob-cli-s9.11.1.md) | 2026-11-30 19:26:38 EST |
| bob-cli--plans | [`bob-cli--plans@d730867`](https://github.com/bobs-org/bob-cli--plans/commit/d73086707ee610f8d31d09b03978bd4725f99074) | docs(plans): mark reconcile lock epic and closeout tale done | [bob-cli-s9.11.1](bob-cli-s9.11.1.md) | 2026-11-30 19:27:46 EST |
| bob-cli | [`b54acdd`](https://github.com/bobs-org/bob-cli/commit/b54acddfb8632461d8e71a93548300e0f993deda) | feat(tick): add dirty-input gates to tick commands | [bob-cli-s9.12](bob-cli-s9.12.md) | 2026-11-30 20:31:05 EST |
| bob-cli | [`4585fac`](https://github.com/bobs-org/bob-cli/commit/4585fac7ccce54354ef23841d1256aac6ad3d91f) | feat(cache): add shared vault fact cache core | [bob-cli-s9.10.1.1](bob-cli-s9.10.1.1.md) | 2026-11-30 21:32:51 EST |
| bob-cli | [`3a7d4ab`](https://github.com/bobs-org/bob-cli/commit/3a7d4ab3bd187c2518bcf634ad022c29dd9ee651) | feat(notebooks): lenient vault cache with snapshot facts and parity tests | [bob-cli-s9.10.1.2](bob-cli-s9.10.1.2.md) | 2026-11-30 22:08:00 EST |
| bob-plugins | [`bob-plugins@6bb804f`](https://github.com/bobs-org/bob-plugins/commit/6bb804fd15f2e139c79d60d75c9f965477b8b640) | fix(obsidian-perf): bound DevTools fetch and raise live-vault matrix bound to 180 min | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 22:20:00 EST |
| bob-cli | [`68f96b6`](https://github.com/bobs-org/bob-cli/commit/68f96b62bcc2c5959c8d8b5cf632a8bf89003fa1) | feat(stats): cache stats inputs for reports | [bob-cli-s9.10.1.6](bob-cli-s9.10.1.6.md) | 2026-11-30 22:29:33 EST |
| bob-cli | [`fe35c8d`](https://github.com/bobs-org/bob-cli/commit/fe35c8d7ce525e383728e9cbab76e5ba810b9d79) | feat(gmail): cache gmail list inputs with live receipt journals | [bob-cli-s9.10.1.5](bob-cli-s9.10.1.5.md) | 2026-11-30 22:38:04 EST |
| bob-cli | [`a506f06`](https://github.com/bobs-org/bob-cli/commit/a506f0689dd2beaa69d3697c3a6bddd074361096) | test(stats): fix stats cache parity harness | [bob-cli-s9.10.1.6](bob-cli-s9.10.1.6.md) | 2026-11-30 22:43:12 EST |
| bob-cli | [`4454c23`](https://github.com/bobs-org/bob-cli/commit/4454c239178d62552b855afd8dd3dff8ceebdead) | feat(projects): cache per-file project facts without freezing dash or parents | [bob-cli-s9.10.1.3](bob-cli-s9.10.1.3.md) | 2026-11-30 22:48:09 EST |
| bob-cli | [`3126f74`](https://github.com/bobs-org/bob-cli/commit/3126f743c8b11fb2fc38628b76584cb30ac3966a) | test(stats): keep parity helpers scoped to stats integration test | [bob-cli-s9.10.1.6](bob-cli-s9.10.1.6.md) | 2026-11-30 22:55:24 EST |
| bob-cli | [`896c548`](https://github.com/bobs-org/bob-cli/commit/896c548d0b2bbb5029aaa25101dcfb721d16590d) | test(stats): keep cache parity helpers test-local | [bob-cli-s9.10.1.6](bob-cli-s9.10.1.6.md) | 2026-11-30 23:10:44 EST |
| bob-cli | [`07baa52`](https://github.com/bobs-org/bob-cli/commit/07baa5291f2ce7b476b405bb9ffd20f9a0f70be6) | test(stats): keep cache parity helpers test-local | [bob-cli-s9.10.1.6](bob-cli-s9.10.1.6.md) | 2026-11-30 23:19:54 EST |
| bob-cli | [`c8e1ecc`](https://github.com/bobs-org/bob-cli/commit/c8e1ecc2b887bfe5992471c77e17a1eae310b75e) | test(stats): keep cache parity helpers test-local. | [bob-cli-s9.10.1.6](bob-cli-s9.10.1.6.md) | 2026-11-30 23:29:12 EST |
| bob-cli | [`9f1db05`](https://github.com/bobs-org/bob-cli/commit/9f1db05de02addfeec02f0893490752238d9e14b) | feat(reconcile): add reconcile-facts vault-cache namespace | [bob-cli-s9.10.1.8](bob-cli-s9.10.1.8.md) | 2026-11-30 23:56:00 EST |
| bob-cli | [`d15e0a6`](https://github.com/bobs-org/bob-cli/commit/d15e0a6d9d605d429d793f2dee055673fa5c216f) | feat(refs): cache note-local reference and reading-task facts | [bob-cli-s9.10.1.4](bob-cli-s9.10.1.4.md) | 2026-12-01 00:32:49 EST |
| bob-cli | [`e7d91c1`](https://github.com/bobs-org/bob-cli/commit/e7d91c19fa7f9f2017906f727e604fbfeb1fac1f) | feat(capture): reuse cached snapshot facts for targets | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 00:52:15 EST |
| bob-cli | [`ac7ebee`](https://github.com/bobs-org/bob-cli/commit/ac7ebee994f5cea6c60356ee2c663a230af06dd2) | test(capture): fix notebook policy test arguments | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 01:15:06 EST |
| bob-cli | [`0594490`](https://github.com/bobs-org/bob-cli/commit/059449053911a6788875a5e9e5bd9657ff1fceab) | fix(capture): skip non-task routes in related calibration | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 02:41:54 EST |
| bob-plugins | [`bob-plugins@b9f2168`](https://github.com/bobs-org/bob-plugins/commit/b9f21686245a22bd97d2b6f33bbd6d2a883cb340) | feat(perf): repair Obsidian profiler and repeat harness | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:03:01 EST |
| bob-plugins | [`bob-plugins@9a9b795`](https://github.com/bobs-org/bob-plugins/commit/9a9b7957ffe31f162b20afbc5fceb2c7c87eafe1) | fix(perf): wait for quick-switcher result to settle | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:18:57 EST |
| bob-plugins | [`bob-plugins@2b9fb27`](https://github.com/bobs-org/bob-plugins/commit/2b9fb2747b704cf7c61b51b4a479b87eb4860b4c) | fix(perf): verify quick-switcher query before selection | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:27:22 EST |
| bob-plugins | [`bob-plugins@da8152b`](https://github.com/bobs-org/bob-plugins/commit/da8152b77488ce8c9686baebac5c0ac5d6af17b8) | fix(perf): diagnose synthetic Obsidian gesture routes | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:45:09 EST |
| bob-plugins | [`bob-plugins@4a263bc`](https://github.com/bobs-org/bob-plugins/commit/4a263bc96aa2ac8217f5c8594ef49db96d19dada) | fix(perf): forward opt-in smoke key diagnostics | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:54:36 EST |
| bob-plugins | [`bob-plugins@703b9ff`](https://github.com/bobs-org/bob-plugins/commit/703b9ffae2f096a44ac3d6ef8e00f07eb0b8e8ed) | fix(perf): bind Ctrl+Enter in profiler fixture | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 05:04:05 EST |

… and 93 more commits

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check guard-note history immediately before adding plan-required notes | 4 |
| read-by | [agent:1j8--code][2] | Need epic context before appending regression note | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--2][3] | Verify the landing epic notes and ensure it remains open | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--3][3] | Recheck epic scope and child completion requirements before closeout | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--4][3] | Review epic acceptance scope and landing notes before closing the plan child | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--5][3] | Need epic scope and landing notes | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--9][3] | Revalidate landing acceptance, prior profiler fidelity blockers, parent context, and the already reconciled docs issue | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--a][3] | Recheck landing bead and parent acceptance evidence after the second failed repeat | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--g][3] | Need parent epic scope and acceptance criteria before deciding whether to keep it open | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--2][4] | Need parent epic state and closure constraints | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--4][4] | Ensure the root epic stays open while closing the child landing scope | 2 |
| read-by | [agent:bob-cli-s9.15.1.land--b][4] | Re-read the editor hot path epic before normal closeout | 3 |
| read-by | [agent:bob-cli-s9.16.1.4--6][5] | Verify the outer epic remains open after phase close | 2 |
| read-by | [agent:bob-cli-s9.16.1.land--1][6] | Verify the parent epic remains open after landing closeout | 2 |
| read-by | [agent:bob-cli-s9.19.7.5][7] | Read note #10 apollo failure for editor gate | 3 |
| read-by | [agent:bob-cli-s9.2][8] | need epic plan path | 1 |
| read-by | [agent:bob-cli-s9.3][9] | Check epic notes and sibling phases for context | 1 |
| read-by | [agent:bob-cli-s9.7][10] | Need epic scope for dedupe-tasks dependencies | 1 |
| read-by | [agent:bob-cli-s9.8][11] | Need parent epic context and decisions governing this phase | 1 |
| read-by | [agent:bob-cli-tu.land][12] | Verify ordinal of the landing triage note before correcting its cross-reference | 2 |
| read-by | [agent:bob-cli-us.land][13] | Check causal link between s9.5 fsmonitor tuning and the hard-link deletion bug proposed by bob-cli-us.1 | 1 |
| read-by | [agent:gm][14] | Review the epic for changes that could break current behavior | 1 |
| read-by | [agent:gm.f0][15] | Follow-up risk review: check epic status and notes for changes since the first report | 1 |
| read-by | [agent:research.7b.cld][16] | Know scope of existing latency epic so capture perf research does not duplicate it | 1 |
| read-by | [agent:research.7b.final][17] | Consolidating capture panel performance research; verifying cited beads on task-link discovery caching and Obsidian latency epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j8.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.4.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.5/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.2/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.3/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.7/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.8/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7b.cld/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7b.final/README.md

<!-- sase:referenced-by:end -->
