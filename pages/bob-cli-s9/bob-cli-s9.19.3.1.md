# Bead: bob-cli-s9.19.3.1 — Remove the burst coordinator's idle Long Tasks at their measured source

[Bead Pages](../README.md) / [bob-cli-s9.19.3](bob-cli-s9.19.3.md) / bob-cli-s9.19.3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md) · **Assignee:** `bob-cli-s9.19.3.1.land`
**Created:** 2026-12-04 12:33:16 EST · **Closed:** 2026-12-06 12:23:57 EST
**Plan:** [202612/burst\_long\_task\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_long_task_remainder.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/burst_long_task_remainder.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:15575a3da72589300a9ef251 | attached via sase artifact create --bead |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_long_task_remainder.md

<!-- sase:links:end -->

## Description

The background profile shows no idle Long Tasks from burst-coordinator lanes, and its Long Task count matches a coordinator-disabled control in the same run, so bob-cli-s9.19.3 can close.

## Notes

[2026-12-04T21:04:09Z · bob-cli-s9.19.3.1.land] LAND AUDIT / REMAINING WORK: Read the epic (no prior own notes), all notes on children .1/.2/.3, parent phase bob-cli-s9.19.3 notes #1-#9, approved plan:202612/burst_long_task_remainder.md, the containing plan, and governing decision records. Verified bob-plugins implementation commits 7df35a63 and 90187e52 against current source at 9ff8e387: TasksDate/recurrence/invalid-date signature support, incremental per-note evaluation, external direct/bypass/sliced lane tracing, sanitized attribution, matched identity enforcement and aggregate metrics are implemented. Independently ran 100 focused freshness/profiler tests: all passed. Generated plugin bundles pass build-plugins.mjs --check. Read diagnostic file:explicit:1dfd12d27b10852c22f8000f and matched comparison file:explicit:17c29306311995cb6ab77a86. The measurement phase completed its work but only 1/4 acceptance targets passes: final lane Long Task median 10 versus required 0, total 26 versus control 10 (allowed +/-2), maximum median 395 ms versus control p95 385, idle ledger CPU -34.39% (pass). These failures remain epic work; no epic or parent closure and no done plan status. The matched_control DECISION remains binding. Source changes honor read-time freshness/status semantics, add no daemon, and touch no release version/changelog. Integration review: non-epic plugin commits since the first epic commit are ce4d7528 and 9ff8e387 (Track Card rendering and UI acceptance); also inspected in-window Track commits 2d01b203/e8fb1e62 through the implemented tree. Later CLI commits b6c3fdbb and 0af091a4 concern capture aliases/glossary. No direct feature integration patch was needed; new acceptance must use the current combined plugin build and reconcile the documented concurrent-deploy drift. epic-symbols currently reports no entries; neither checkout has a symvision recipe. A medium tale will cover only freshness build cost, attribution and repair of the remaining coordinator-caused gap, strict matched remeasurement, and this epic plus parent-phase closeout.

[2026-12-04T21:06:02Z · bob-cli-s9.19.3.1.land] FOLLOW-UP TRIAGE (completed by the lander before proposing the tale): Used /sase_new_task, searched all statuses, swept all 78 tasks created in the last week, inspected active epic scopes and the plausible bob-cli-kn / bob-cli-ri / bob-cli-s9.19 / bob-cli-s9.19.4 records. (1) Child bob-cli-s9.19.3.1.1 note #2 (freshness signature cost) and child .2 note #2 (freshness lane Long Tasks) describe the same unmet acceptance requirement: retained as epic work in the remaining tale, no separate task. Child .3 note #1 reports failed acceptance rather than resolving these proposals. (2) Parent bob-cli-s9.19.3 note #1 (fresh-checkout npm setup): declined as already documented; current bob-plugins AGENTS.md explicitly requires npm ci after checkout/lock changes, and npm ci succeeded before the focused tests. (3) Parent note #5, proposed by bob-cli-s9.19.3.1.3: created medium bug bob-cli-uh. Independent 9ff8e387 harness reproduction gives 100 full basename rebuilds / 650000 path visits for 100 existing-path metadata edits among 6500 notes. Code predates the epic (4ef761a6e). Related bob-cli-kn covers one final warmUp endBatch tail, so it is not the same event-path defect; linked as related. (4) Parent note #6, same proposer: created medium bug bob-cli-ui. Independent 250-node tree reproduction gives 2500 parent-link resolutions for 10 unchanged-node events with generation unchanged. Code predates the epic (9317ce32d). Read the downstream card-refresh plan: bob-cli-s9.19.4 coalesces cabinet callbacks and delayed rebuilds, not this direct tree-model handler; linked as related without a dependency. Evidence for both tasks: file:explicit:15575a3da72589300a9ef251. (5) Parent note #7 (relationIndexApplyFile continuation batching): declined as a separate task because the proposed continuation pile-up is explicitly unverified. Retained the stack as a diagnostic candidate in the epic remainder; fixing any measured coordinator-caused excess remains epic work. (6) Parent note #8 (one approximately 63 ms bank spawn): declined as a new task. The unlocked-load diagnostic shows one synchronous process setup, not an unnecessary request or repeated-spawn defect, and the matched report cannot assign it a count. Delaying required visible data or introducing a resident process is not justified by this evidence. bob-cli-ri already tracks unnecessary workspace-event revalidation, but no evidence ties this particular spawn to that trigger, so no false +1. (7) Parent note #9 (non-lane attribution/control excess): retained as epic work because total Long Task acceptance still fails; the tale must explain and fix the coordinator-caused gap and cannot waive the target as unrelated indexing. Dataview stacks alone do not justify another task or plugin change. No additional proposals were found. Preserve all these outcomes in the eventual close note.

[2026-12-06T17:23:57Z · bob-cli-s9.19.7.3.1.3--2] CLOSEOUT: all four matched-control targets pass. Closed by matched-closeout phase bob-cli-s9.19.7.3.1.3 (plan:202612/burst_index_tail_acceptance.md, finishing plan:202612/burst_acceptance_closeout.md sections 2-4).

SOURCE AND DRIFT AUDIT (bob-plugins)
- The measured candidate is master 189250b9, clean. It carries this epic's work and its continuation:
  - 7df35a63: incremental freshness note cache for TasksDate, recurrence, and invalid dates.
  - 90187e52: --lane-trace attribution and matched identity.
  - 5b9056e2: compact freshness signatures; the memo is reused across lanes.
  - 2c0b411a: sanitized subsystem buckets for idle Long Tasks.
  - 5e4ec4ca: freshness memo builds sliced across macrotasks.
  - deebb8f4, b1937aff, 1a0ef775: cold-index milestones, a pre/post-index split, and a 300 s window cap.
  - 087e3cb9: cold-index activation gating. b0157f3d reverts it, so metadata events start bursts again.
  - These sit on the earlier slicing commits 902161c0 and cdefbc4d.
- Drift 9ff8e387..189250b9 is 26 commits. Besides those above, they are unrelated Track Card, Record Card, Album, and field-description features.
- Drift 189250b9..dcfbc0da (current master) is 6 unrelated Schema Card, Stats Strip, soft-ink, and reorder commits. Six fragments are byte-identical between the two: burst coordinator 169, lifecycle 170, relation-index lifecycle 171, freshness 225 and 226, and Gaps paint 278e.
- bob-cli 0af091a4..HEAD is 30 commits. None concerns bursts, the profiler, freshness, or plugin sync.
- No integration patch was needed.
- sase bead epic-symbols bob-cli-s9.19.3.1: no entries. `just symvision`: no such recipe in bob-cli or bob-plugins.

MATCHED 5+5 (athena, 2026-12-06 13:09-16:58Z)
- Runner: run-obsidian-perf-repeat.cjs --background-only --lane-trace --idle-ms 300000 (decision idle_window = index_complete).
- Shared: frozen input 3e6cb21e, fixture 2026-12-03, Obsidian 1.15.1, a frozen bob 0.6.0 copy (sha256 0a19c051, unchanged before and after), tool a684c4b7.
- Control: 189250b9 with only setupBurstRefreshCoordinator() removed, bob-ledger-tools main.js 0864ab65.
- Candidate: 189250b9, main.js e0e17a7f. Only that main.js differs across the 12 managed bundles.
- 19/19 plugins in every sample the watcher read (9 of 10). The runner published candidate sample 5 before the watcher's poll, so its plugin counts were not logged; the result holds without it.
- T2 is scored one-sided per Bryan's 2026-12-06 decision (bob-cli-s9.19.7.3.1.3 note #1).
- T1 lane-attributed idle Long Tasks: candidate median 0 [0,0,0,0,0]. PASS.
- T2 idle Long Task count: candidate 10 [12,10,9,12,8] vs control 20 [16,28,20,16,29]. PASS. The whole-profile count is 17 vs 27, also PASS.
- T3 idle Long Task max: candidate median 123 ms vs control p95 189. PASS. The whole-profile max, which includes startup, is 388 vs p95 395, also PASS.
- T4 idleCpu:bob-ledger-tools: candidate 25,548.6 ms vs control 74,885.5, 65.9% below. PASS.
- Window: metadata-clean lands inside the window in 5/5 samples per side (control median 181.2 s, candidate 96.3 s). Settle margin is at least 108 s. All idle Long Tasks are pre-index; post-index is 0.
- Trace: active in 5/5, 0 dropped runs, no coordinator replacement. No lane has a run over 50 ms.
- Run 1 (10:49-12:51Z) refused to publish because the shared bob was reinstalled mid-run. It is not scored.

GESTURE (walk Long Tasks well under the 30 limit)
- The unmodified candidate crashes 2/2 at walk setup with CodeMirror "Block decorations may not be specified via plugins". The Gaps ghost-row widget is the cause, not the burst work; see bob-cli-s9.19.7.3.1.3 notes #3-#4.
- The run therefore used a probe: 189250b9 with only block:true dropped from that widget (main.js 22edf25a; all other bundles hash-identical).
- walk 3,934.40 ms / 2 Long Tasks. The steady-state sample is one 3,734 ms task, mostly unattributed non-plugin time; bob-ledger-tools is 31.9 ms.
- close_task 2,641.00 ms / 4.
- References: s9.19.7.3 note #1 walk 2,388.10 / 3 and close_task 2,186.40 / 8; s9.19.3 note #4 walk 3,128.50 / 4 and close_task 2,536.90 / 7; s9.18 matrix final walk 1,755.85 / 42 (p95 8,036.70) and close_task 2,148.05 / 25.

DEPLOY RECONCILIATION
- Other checkouts deployed during the work: 7855bf47 at 12:42Z, then 0a6a69fb plus uncommitted changes at 15:37Z.
- The vault now holds main.js f2a2d115, manifest 349cffdb, and styles 23ec8744. All three equal master dcfbc0da exactly.
- That build carries byte-identical burst code. The profiler loads plugins from checkouts, so the measured bytes were unaffected. Nothing was overwritten.

ARTIFACTS (on bob-cli-s9.19.3)
- Comparison report: file:explicit:3d0b50d996378e3558afcf0e
- Sample report: file:explicit:b78bcd9828fb66102a7eb5d7
- Gesture report: file:explicit:5f87d4995359d549157b6179
- Runner comparison JSON/MD: file:explicit:e10ac32996ad695afe27c8cd, file:explicit:f5b5d4eda50fce6a5ea48621
- Control samples JSON/MD: file:explicit:cff9dff67317565

… and 4524 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.1.land.md) | [bob-cli-s9.19.3.1](bob-cli-s9.19.3.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@5b9056e`](https://github.com/bobs-org/bob-plugins/commit/5b9056e26f7bde2e5e23f914bf33c33904c7504f) | perf(ledger-tools): compact freshness signatures and reuse memo across lanes | [bob-cli-s9.19.3.1](bob-cli-s9.19.3.1.md) | 2026-12-04 16:38:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.3.1.2][1] | Need epic context and notes | 1 |
| read-by | [agent:bob-cli-s9.19.7.3--6][2] | Review inherited acceptance report and closure criteria for coordinator burst | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.3--2][3] | matched-closeout: need closeout note requirements and note #2 triage | 2 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][4] | Need status and latest notes for epic landing reconfirmation | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.3.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md

<!-- sase:referenced-by:end -->
