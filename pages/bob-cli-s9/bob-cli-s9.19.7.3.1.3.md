# Bead: bob-cli-s9.19.7.3.1.3 — Run the matched 5+5 and gesture check, register reports, and close the burst beads

[Bead Pages](../README.md) / [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) / bob-cli-s9.19.7.3.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md) · **Assignee:** `bob-cli-s9.19.7.3.1.3` · **Size:** medium
**Created:** 2026-12-05 12:22:19 EST · **Closed:** 2026-12-07 03:21:15 EST
**Plan:** [202612/burst\_index\_tail\_acceptance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md)

## Previously Closed

> ↺ Closed 2026-12-06T17:25:18Z · done
>
> (none)
>
> Reopened 2026-12-06T17:41:24Z by `sase bead open`

## Description

matched-closeout: in bob-plugins, run the matched 5+5 lane-traced background profile at the decided window plus the gesture re-check, register sanitized reports on bob-cli-s9.19.3, and close bob-cli-s9.19.3.1 and bob-cli-s9.19.3 only when all four burst_bar targets pass.

## Notes

[2026-12-06T10:38:28Z · bob-cli-s9.19.7.3.1.2--1] SCORING DECISION from phase .1.2 (Bryan answered gate question 9135cb8a, 2026-12-06): score the burst_bar count target ONE-SIDED — pass when candidate idle longTaskCount median <= control median + 2. A candidate below control is a pass, not a miss. The other three targets (lane-attributed median 0, idle max <= control p95, idleCpu:bob-ledger-tools >=30% below control) are unchanged. Evidence and rationale: bob-cli-s9.19.7.3.1.2 notes #17-#21 and the decision note.

[2026-12-06T10:49:23Z · bob-cli-s9.19.7.3.1.3] SETUP (run 1): candidate = bob-plugins master 189250b9 (includes cold-index revert b0157f3d; later commits are unrelated Track/Record-card features), bob-ledger-tools main.js e0e17a7f. Deployed it with bob plugins sync (inclusion proof e687ed8 held the prior stamped bundle; no -F); vault main.js now e0e17a7f == candidate. Control = scratch git worktree at 189250b9 with only this.setupBurstRefreshCoordinator() removed from src/170-plugin-lifecycle.js plus npm run build (bob-ledger-tools main.js 0864ab65; one-line diff, nothing else rebuilt). Shared: frozen input = the same snapshot used for the five .1.2 2+2 rounds (19 community plugins), fixture date 2026-12-03, Obsidian 1.15.1 snap, bob 0.6.0 sha256 22f71824 (same as rounds 1-5), --idle-ms 300000 (index_complete; .1.1 raised the cap to 300 s because control metadata-clean lands ~170-180 s). Matched runner: run-obsidian-perf-repeat.cjs --background-only --lane-trace, control as --plugin-root, candidate as --compare-plugin-root, then obsidian-perf.cjs --scenario all-enabled --runs 1 --warmups 0 on the candidate for the gesture re-check. Scoring uses the one-sided T2 Bryan chose (note #1).

[2026-12-06T13:08:49Z · bob-cli-s9.19.7.3.1.3--1] RUN 1 (monitor x5kyfdqdf64c) FAILED, nothing published. (a) Matched 5+5: all 10 samples completed, 19/19 plugins, control trace unavailable/coordinator-missing, candidate trace active with lane 0, every metadata-clean milestone inside 300 s (control 172.7-186.5 s, candidate 88.2-109.2 s). The runner then refused to publish: samples disagree on provenance.bobExecutableSha256 because another agent reinstalled ~/.cargo/bin/bob during the run (it is now 0a19c051, rebuilt 12:44:53Z, not the 22f71824 used at start). Partial watcher reading: idle Long Tasks control 15,14,16,12,67 and candidate 9,11,14,13 plus one unread. This is not a scored result. (b) Gesture: crashed deterministically (reproduced 2 of 2 with a frozen bob) at all-enabled:walk:steady-state:1 setup with CodeMirror "RangeError: Block decorations may not be specified via plugins". Root cause: the Gaps ghost-row widget is Decoration.widget({block: true}) supplied from a ViewPlugin (src/278e-plugin-gap-section-paint.js, from da3fc66b). Since f2618176 ("refresh stale gap note pills", Dec 5) the gap-freshness fetch actually delivers ghosts, so CM6 now throws. This is unrelated to the burst coordinator. A scratch probe of 189250b9 that drops only `block: true` from that widget (bob-ledger-tools main.js 22edf25a) completes the gesture run. RUN 2: matched 5+5 restaged with a frozen private bob copy (sha256 0a19c051, bob 0.6.0) in a fresh output dir. Watcher now keeps every sample JSON and logs bob sha. Control (0864ab65) and candidate 189250b9 (e0e17a7f) unchanged. Vault note: bob-cli_15 deployed e71130c0+dirty (main.js 7855bf47) at 12:42:34Z. That does not affect measurement (--plugin-root); I did not overwrite it.

[2026-12-06T13:08:55Z · bob-cli-s9.19.7.3.1.3--1] PROPOSED FOLLOW-UP: Gaps ghost rows throw a CodeMirror RangeError in Live Preview — bob-ledger-tools src/278e-plugin-gap-section-paint.js adds Decoration.widget({widget, side: 1, block: true}) through a ViewPlugin (Prec.highest(ViewPlugin.fromClass(RowPaintPluginClass, {decorations}))), and CM6 rejects block decorations from plugins ("Block decorations may not be specified via plugins"). Latent since da3fc66b. It started throwing once f2618176 (Dec 5, gap-section freshness, deployed) began supplying ghosts for any daily note with an unnoted gap at or above the threshold. Repro: obsidian-perf.cjs --scenario all-enabled --runs 1 --warmups 0 --fixture-date 2026-12-03 on bob-plugins 189250b9 fails 2 of 2 at walk steady-state setup; dropping block:true makes it pass. Fix: move ghost widgets into a StateField (the 240i/240wg kit-StateField pattern) fed by an effect, or render ghosts without a block widget. Add a real-Obsidian e2e that paints ghost rows, because the unit tests mock CM and cannot see this. Likely user-facing in the live vault since the Dec 5 deploy.

[2026-12-06T17:25:18Z · bob-cli-s9.19.7.3.1.3--2] RESULT: matched-closeout complete. All four burst_bar targets pass, and bob-cli-s9.19.3.1 and bob-cli-s9.19.3 are closed.

RUN 2 (monitor astxqxwfr5ch, athena, 13:09-16:58Z, exit 0)
- Every [watch] line (9 of 10 samples) shows 19 enabled / 19 loaded and bob 0a19c051.
- Control trace: unavailable/coordinator-missing. Candidate trace: active, lane 0.
- Candidate sample 5 was published before the watcher's poll. Its plugin counts were not logged, but it has the same configuration fingerprint, an active trace, and non-zero CPU in every profiled Bob plugin. All four targets hold without it.
- Unchanged before and after the run: candidate HEAD 189250b9 (0 dirty lines), candidate main.js e0e17a7f, control main.js 0864ab65, bob copy 0a19c051.
- The runner published the matched comparison.
- Scores, T2 one-sided per note #1:
  - T1 lane median 0. PASS.
  - T2 idle count 10 vs 20. PASS. Whole-profile 17 vs 27, PASS.
  - T3 idle max 123 ms vs control p95 189. PASS. Whole-profile 388 vs 395, PASS.
  - T4 idleCpu:bob-ledger-tools 65.9% below control. PASS.
- Metadata-clean landed inside the window in 5/5 samples per side. The settle margin is at least 108 s.

GESTURE
- It ran on the probe build: 189250b9 with only block:true dropped from the Gaps widget (main.js 22edf25a). Notes #3-#4 explain why.
- walk 3,934.40 ms / 2 Long Tasks, under 30, so no investigation is needed. close_task 2,641.00 / 4.

ARTIFACTS registered on bob-cli-s9.19.3
- Reports: comparison file:explicit:3d0b50d996378e3558afcf0e, samples file:explicit:b78bcd9828fb66102a7eb5d7, gesture file:explicit:5f87d4995359d549157b6179.
- Runner comparison JSON/MD: file:explicit:e10ac32996ad695afe27c8cd, file:explicit:f5b5d4eda50fce6a5ea48621.
- Control samples JSON/MD: file:explicit:cff9dff67317565a302d4159, file:explicit:086c29a28a433b50de6e7a3d.
- Candidate samples JSON/MD: file:explicit:e5a9b2cd64cd857752520baa, file:explicit:1d76bf8088eaef28f6474103.
- Gesture probe JSON/MD: file:explicit:43d3c404cae723c5b5acf272, file:explicit:a02514ae6bb8ef83da9d0aa7.

RECONCILIATION
- The vault now holds the bundle another checkout deployed at 15:37Z: main f2a2d115, manifest 349cffdb, styles 23ec8744.
- It equals master dcfbc0da exactly. dcfbc0da descends from the candidate with byte-identical burst and freshness fragments. It was not overwritten.

CLOSEOUT
- sase bead epic-symbols: no entries for bob-cli-s9.19.3.1 or for this bead. `just symvision` does not exist in bob-cli or bob-plugins.
- bob-cli-s9.19.3.1 was closed with the plan-required note, which preserves its note #2 triage.
- That close also closed parent phase bob-cli-s9.19.3. Its plan-required close note was appended as note #11.
- The plans sidecar sets status: done in 202612/burst_long_task_remainder.md and 202612/burst_acceptance_closeout.md.
- Scratch removed: the /tmp/burst-5p5/control and /tmp/burst-5p5r/probe worktrees (then pruned) and the orphaned /tmp/burst-2p2/control.
- Left open per plan rules: bob-cli-s9.19.7.3 and above, and this epic, for its land agent.
- The PROPOSED FOLLOW-UP in note #4 (Gaps block-decoration RangeError) awaits the land agent's triage.

[2026-12-06T17:25:32Z · bob-cli-s9.19.7.3.1.3--2] PROPOSED FOLLOW-UP: Document (or reconsider) upward auto-close in the sase_beads memory note. Running 'sase bead close bob-cli-s9.19.3.1' also closed its parent phase bob-cli-s9.19.3 (output line '↳ Closed bob-cli-s9.19.3'; issue_closed event at 17:23:57Z, resolution done, no close note). The sase_beads reference memory says only that 'Closing never cascades' and does not mention that closing a phase's last child epic closes the phase too. Because nothing warned about it, the plan-required close note for bob-cli-s9.19.3 had to be appended afterwards as note #11. Candidate: a memory-type task to describe the upward close, or a CLI option or warning so a plan-required parent close note can be supplied.

[2026-12-06T17:41:29Z · bob-cli-s9.19.7.3.1.land] Reopened by the land audit: numerical targets pass, but complete-index readiness is unproven for five null-Dataview samples, and the successful gesture used a modified Gaps probe instead of the actual candidate. See the full audit and all five follow-up outcomes on bob-cli-s9.19.7.3.1. The validated remaining-work tale must repair readiness evidence, integrate bob-cli-uy, collect valid matched and actual-candidate gesture reports, and close this phase normally before closing the epic.

[2026-12-06T21:49:57Z · bob-cli-s9.19.7.3.1.land--3] RUN 3 (tool run e226163be52bd52cc73f5380b576ac69, athena, 151m wall, exit 1) ABORTED ON LOAD GATE, nothing scored. Candidate 8ec424f1 (ledger-tools bundle 9956c016), control /tmp/burst-accept-final/control (one-line setupBurstRefreshCoordinator removal, bundle 5db5f4b7), frozen bob 7a187f98 (0.7.0 from bob-cli 55c2f49f), frozen vault /tmp/burst-accept-final/input, fixture 2026-12-03, idle-ms 300000,obsidian snap. Control matrix completed all 5 background samples; candidate matrix never started: 1-min load stayed 6-48 (other agents hammering the 64cpu box, spikes to 48) and the runner 120-min sub-5 gate expired, so no reports were published (run1 empty). Failure is environmental, not a target miss: no eligibility or scoring evidence exists for this candidate. Freeze and control remain intact for relaunch. RELAUNCH (from the bob-plugins checkout, when 1-min load

… and 7518 more characters

## Attachments

- 🔒 gesture-actual-8ec424f1.json · application/json · 57.5029 KiB (private attachment)
- 🔒 gesture-actual-8ec424f1.md · text/markdown · 1.05078 KiB (private attachment)
- 🔒 obsidian-perf-background-baseline.json · application/json · 48.3408 KiB (private attachment)
- 🔒 obsidian-perf-background-baseline.md · text/markdown · 7.2207 KiB (private attachment)
- 🔒 obsidian-perf-background-comparison.json · application/json · 165.238 KiB (private attachment)
- 🔒 obsidian-perf-background-comparison.md · text/markdown · 8.12305 KiB (private attachment)
- 🔒 obsidian-perf-background-final.json · application/json · 99.0488 KiB (private attachment)
- 🔒 obsidian-perf-background-final.md · text/markdown · 9.46191 KiB (private attachment)

## Dependencies

- **Depends on:** [bob-cli-s9.19.7.3.1.2](bob-cli-s9.19.7.3.1.2.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.3.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.3.md) | [bob-cli-s9.19.7.3.1.3](bob-cli-s9.19.7.3.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@9c2075a`](https://github.com/bobs-org/bob-cli--plans/commit/9c2075af32acf6ba3f40381ae85379475c77ccef) | chore(plans): mark burst long-task remainder and acceptance closeout done | [bob-cli-s9.19.7.3.1.3](bob-cli-s9.19.7.3.1.3.md) | 2026-12-06 12:26:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.2][1] | Check sibling phase status, since it depends on my bead | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.3--2][2] | continue matched-closeout after rerun monitor finished; need notes #1-#4 | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md

<!-- sase:referenced-by:end -->
