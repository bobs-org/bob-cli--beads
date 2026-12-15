# Bead: bob-cli-s9.19.7.3.1.2 — Let cold indexing start bursts again and fix any coordinator-caused excess

[Bead Pages](../README.md) / [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) / bob-cli-s9.19.7.3.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md) · **Assignee:** `bob-cli-s9.19.7.3.1.2` · **Size:** medium
**Created:** 2026-12-05 12:22:19 EST · **Closed:** 2026-12-06 05:38:41 EST
**Plan:** [202612/burst\_index\_tail\_acceptance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:226e9adf2890ccae45bd92ec | attached via sase artifact create --bead |
| related | file:explicit:817f69bca66e2897dd66af2d | attached via sase artifact create --bead |
| related | file:explicit:ac05c4c0691b2232e3835d7c | attached via sase artifact create --bead |
| related | file:explicit:c33800090c5383d32b48b52e | attached via sase artifact create --bead |
| related | file:explicit:c43626b0cb65c29f772f6e3b | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

cold-index-coalescing: in bob-plugins bob-ledger-tools, revert the activationAllowed gating (or apply the fixed_70s fix), fix every surviving coordinator-caused bucket excess with tests, keep relation-index reads exact, deploy, and post a passing 2+2 paired diagnostic at the decided window.

## Notes

[2026-12-05T22:26:43Z · bob-cli-s9.19.7.3.1.2--1] 2+2 diagnostic at 300s window: MISS (1 of 4 burst_bar targets pass). Report: file:explicit:c33800090c5383d32b48b52e. Control = coordinator-off scratch (/tmp/burst-2p2/control, base b1937aff + revert + coordinator disable), idle LT 39/13, metadata-clean 181s/171s. Candidate = linked checkout b0157f3d (activationAllowed revert, coordinator on), idle LT 8/10, metadata-clean ~97s, relation-index-publish 7 runs / ~25ms total (vs 24,700ms median in the old failing run). Targets: (1) lane-attributed median 0: raw [0,1] median 0.5 FAIL — one 55ms freshness-status-bar lane run overlapped a Long Task in candidate-2; (2) idle count within 2 of control: control [39,13] median 26 vs candidate [8,10] median 9 FAIL — candidate stably lower, but control spread (32 vs 6 obsidian-bucket tasks) dwarfs the +/-2 band, so the median comparison is noise-dominated at n=2; (3) idle max at most control p95: candidate median 117 vs control p95 116 FAIL by 1ms (overall-max reading would pass: 342 vs p95 353); (4) idleCpu:bob-ledger-tools >=30% below: 26120 vs 73253 (35.7% of control) PASS, both samples consistent. Index_complete decision satisfied: all milestones inside 300s; all tasks pre-index, post-index 0 both sides. Bead stays open; iterating in phase.

[2026-12-05T22:26:55Z · bob-cli-s9.19.7.3.1.2--1] PROPOSED FOLLOW-UP: control idle Long Task spread 39 vs 13 across the 2+2 pair (obsidian bucket 32 vs 6) dominates the +/-2 count band — calibrate the count target against measured control variance or grow the diagnostic sample count before the matched 5+5

[2026-12-05T22:27:00Z · bob-cli-s9.19.7.3.1.2--1] PROPOSED FOLLOW-UP: one 55ms freshness-status-bar lane run overlapped an idle Long Task in candidate-2 (lane-attributed count [0,1]) — check whether status-bar lane scheduling during cold index can be deferred/coalesced without slowing index completion

[2026-12-05T22:30:27Z · bob-cli-s9.19.7.3.1.2--1] Root cause T1 (lane-attributed [0,1]): the single attributed task (candidate-2, startMs 51328, 58ms, pre-index) is GC-dominated — 45.6ms gc of 58ms; the overlapping freshness-status-bar lane run contributed ~5ms (bob-ledger-tools:run 2.1ms + program 3.2ms). Overlap attribution, not lane-caused work. No coordinator code change can legitimately move this; changing lane timing to dodge GC pauses would game the metric. No fix warranted.

[2026-12-05T22:30:32Z · bob-cli-s9.19.7.3.1.2--1] Root cause T3 (idle max 117 vs control p95 116): the max task is the same Dataview cold-index task in all four samples — control-1 116ms, control-2 110ms, candidate-1 118ms, candidate-2 116ms, all dataview-bucketed at ~40-63s. 1ms miss is measurement noise on a shared task; Dataview is off-limits (leave-non-coordinator-subsystems). No fix warranted.

[2026-12-05T22:30:37Z · bob-cli-s9.19.7.3.1.2--1] Root cause T2 (count 9 vs control median 26): per-bucket medians show candidate <= control in every material bucket (obsidian 2 vs 19, gc 0.5 vs 1.5, dataview 3.5 vs 3, unknown 2 vs 2) — no coordinator-caused excess exists to fix. The two-sided +/-2 reading penalizes the candidate for doing less work; the control spread (39 vs 13, obsidian bucket 32 vs 6) makes a 2-sample median band meaningless. Target needs one-sided (candidate <= control+2, which passes 9 <= 28) or variance-aware calibration by the land agent. No code fix warranted; running a round-2 reproducibility pair.

[2026-12-05T22:31:31Z · bob-cli-s9.19.7.3.1.2--1] No code fix this iteration: all three misses root-caused to measurement/attribution noise or target calibration, with no coordinator-caused excess in the candidate (per-bucket medians candidate <= control everywhere material). Round-2 reproducibility pair deferred: lane still holds staged monitor krvky0 from the prior turn, which cannot be stopped while staged; round-1 files restored to standard paths so its follow-up verifies cleanly and concludes MISS (no close). Next turn: after krvky0 settles, stage a fresh full 2+2 (controls + candidates) into new paths, analyze, register, note, and revisit the T2 one-sided-vs-two-sided calibration with both rounds in view.

[2026-12-05T22:33:58Z · bob-cli-s9.19.7.3.1.2--1] Storm anatomy (round-1 reanalysis): control-1 carries a 20-task storm at 124-128s idle (19 pure-obsidian bucket + 1 block-id-prompt), which control-2 lacks entirely. Ex-storm, control-1 is 19 tasks (obsidian 13) vs control-2 13 (obsidian 6) — coordinator-off cold indexing is storm-regimed with 2x run-to-run swing even without the storm. Candidate shows no storm in either sample (tight 40-61s clusters). The entire T2 gap is this storm regime, i.e. uncoalesced Obsidian-side work the candidate eliminates; there is no candidate-side excess to fix. This also bounds the future 5+5: expect control medians to swing with storm presence.

[2026-12-05T22:34:03Z · bob-cli-s9.19.7.3.1.2--1] Measurement caveat for the 5+5: the trace classifies candidate tasks at 97.8s/98.4s as pre-index while reported metadataCacheCleanMs is 96.9s/97.3s — live-trace milestone vs reported milestone differ by ~1s. Milestone precision is ~1s; fine for the 300s window, do not over-read second-scale orderings. Post-index stays 0 on both sides by the trace classification.

[2026-12-05T22:34:08Z · bob-cli-s9.19.7.3.1.2--1] No fresh samples this turn: lane still holds unstoppable staged monitor krvky0 (stop refuses while staged), so no new monitor can start; host load 5.45 and rising vs the <5x3 gate plus ~8min/sample exceeds the synchronous ceiling for even one inline sample. Round-1 files re-verified intact (4/4 background-only 300s lane-traced 19-plugin fingerprint). Verdict unchanged: MISS 1-of-4, bead stays open. Next: after krvky0 settles, run the fresh full 2+2 to new paths.

[2026-12-05T22:35:22Z · bob-cli-s9.19.7.3.1.2--1] Candidate-side reproducibility (round 1): idleCpu:bob-ledger-tools [26004.8, 26234.6] (+-0.4%), relation-index-publish [24.7, 25.4]ms, idle max [118, 116], idle count [8, 10] — the candidate is highly stable; every bit of pair variance sits on the control side (storm present/absent: idle LT 39/13, obsidian bucket 32/6). The candidate is 5+5-ready as built; the control needs a storm-aware design (more samples, or storm-conditional analysis), not a candidate fix.

[2026-12-05T22:35:27Z · bob-cli-s9.19.7.3.1.2--1] Close criteria for this bead, for the land agent: (a) a fresh 2+2 passing all four two-sided requires control median in [7,11] with candidate ~9 — unlikely given storm-regime control, and a luck-pass would not be trustworthy; (b) the defensible path is calibrating T2 to its evident intent (candidate must not exceed control+2 — passes 9 <= 28) plus T1/T3 confirmed as noise (GC-overlap attribution; shared Dataview task), then proceed to the matched 5+5 where medians stabilize. Recommend (b); this bead should close on the calibration decision + round-1 evidence, not on a forced green rerun.

[2026-12-05T22:36:34Z · bob-cli-s9.19.7.3.1.2--1] Still blocked on fresh 2+2: krvky0 remains staged (stop refused, lane rejects new monitors) and host load 7.2 falling but above the gate. Round-1 files re-verified 4/4 OK; verdict and close criteria unchanged (see prior notes). Unblock needs krvky0 settled plus sustained load <5.

[2026-12-05T22:45:21Z · bob-cli-s9.19.7.3.1.2--1] Fresh round-2 control sample r2-control-1 (/tmp/burst-2p2/r2-control-1.json, verified background-only 300s lane-traced 19-plugin frozen fingerprint): idle LT 12, max 117, meta-clean 172.7s, ledger CPU 70628.8, ZERO tasks in the 123-129s storm window (storm did not recur; 2 of 3 controls storm-free). Control idle counts now 39/13/12 (median 13); candidate [8,10] median 9. Two-sided T2 gap narrows to |9-13|=4 but still misses; one-sided (candidate <= control+2) passes 9 <= 15. Storm confirmed one-off; typical control ~12-13 vs candidate ~9. Bead stays open; remaining round-2 samples (control-2, candidate pair) pending lane/load.

[2026-12-05T22:53:26Z · bob-cli-s9.19.7.3.1.2--1] Round-2 control sample r2-control-2 verified OK (background-only 300s lane-traced 19-plugin frozen fingerprint): idle LT 18, max 134, meta-clean 176.8s, ledger CPU 72342.3, no 123-129s storm (3 of 4 controls storm-free) but a 6-task cluster at 170-174s just before clean. Control idle counts now 39/13/12/18 (median 15.5); candidate median 9. Two-sided T2 gap |9-15.5|=6.5 still misses; one-sided passes 9 <= 17.5.

[2026-12-05T23:01:13Z · bob-cli-s9.19.7.3.1.2--1] Round-2 candidate sample r2-candidate-1 verified OK: idle LT 13 (vs round-1 8/10), max 160, lane-attributed 0, meta-clean 105.3s (slower than round-1 ~97s), ledger CPU 30051.8 (above round-1 ~26k, still far below control ~71-75k), relation-index-publish 21 runs / 65.3ms total (more runs than round-1 7/25ms, still tiny). Candidate count drifting up 8/10/13 as meta-clean slows 97/97/105s — slower indexing admits more tail tasks; watch r2-candidate-2.

[2026-12-05T23:10:19Z · bob-cli-s9.19.7.3.1.2--1] Round-2 2+2 verdict: MISS 2-of-4. Report: file:explicit:c43626b0cb65c29f772f6e3b. Fresh samples r2-control [12,18], r2-candidate [13,11] (all verified background-only 300s lane-traced 19-plugin fingerprint). T1 lane-attributed [0,0] PASS (round-1 GC-overlap flake did not recur). T4 CPU 39.7% of control PASS, third stable reading (35.7/39.7%). T2 FAIL by one task: |12-15|=3 (control median 15). T3 FAIL: candidate median 141 [160,122] vs control p95 134 — both candidate maxes GC-dominated and unattributed; control max 134 also its own outlier. Cross-round counts — control 39/13/12/18, candidate 8/10/13/11: distributions now overlap with candidate always <= control; two-sided T2 fails every round by 1-4 while one-sided (candidate <= control+2) passes every round. Calibration question is now settled by data: recommend one-sided T2 to the land agent. Bead stays open.

[2026-12-05T23:42:17Z · bob-cli-s9.19.7.3.1.2--1] Round-3 2+2 verdict: MISS 3-of-4. Fresh samples verified OK (frozen fingerprint): control idl

… and 7153 more characters

## Dependencies

- **Depends on:** [bob-cli-s9.19.7.3.1.1](bob-cli-s9.19.7.3.1.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-s9.19.7.3.1.3](bob-cli-s9.19.7.3.1.3.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.3.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.2/README.md) | [bob-cli-s9.19.7.3.1.2](bob-cli-s9.19.7.3.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b0157f3`](https://github.com/bobs-org/bob-plugins/commit/b0157f3d93df5493848bb6e55ae2a62556ab0423) | fix(bob-ledger-tools): let cold-index metadata start refresh bursts again | [bob-cli-s9.19.7.3.1.2](bob-cli-s9.19.7.3.1.2.md) | 2026-12-05 16:47:40 EST |
| bob-plugins | [`bob-plugins@1a0ef77`](https://github.com/bobs-org/bob-plugins/commit/1a0ef77510affe2cb069cdb655ed6b85b8a3207f) | test(profiler): align idle-window rejection with the 300 s cap | [bob-cli-s9.19.7.3.1.2](bob-cli-s9.19.7.3.1.2.md) | 2026-12-06 03:46:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md

<!-- sase:referenced-by:end -->
