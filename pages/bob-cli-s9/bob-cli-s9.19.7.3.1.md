# Bead: bob-cli-s9.19.7.3.1 — Measure the cold-index tail fairly, restore cold-index coalescing, and pass burst acceptance

[Bead Pages](../README.md) / [bob-cli-s9.19.7.3](bob-cli-s9.19.7.3.md) / bob-cli-s9.19.7.3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md) · **Assignee:** `bob-cli-s9.19.7.3.1.land`
**Created:** 2026-12-05 12:22:18 EST · **Closed:** 2026-12-07 08:04:34 EST
**Plan:** [202612/burst\_index\_tail\_acceptance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/burst_index_tail_acceptance.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md

<!-- sase:links:end -->

## Description

bob-ledger-tools's burst coordinator coalesces cold-index work again; a matched 5+5 lane-traced background profile in a window that both builds finish indexing inside passes all four burst_bar targets; bob-cli-s9.19.3.1 and bob-cli-s9.19.3 are closed so the land agent can close bob-cli-s9.19.7.3.

## Notes

[2026-12-06T17:40:27Z · bob-cli-s9.19.7.3.1.land] LAND AUDIT / FOLLOW-UP TRIAGE (2026-12-06): Reviewed this epic (no prior own notes), all three children and every note, plan:202612/burst_index_tail_acceptance.md, governing DECISIONS, actual bob-plugins source, and implementation commits deebb8f4/b1937aff/b0157f3d/1a0ef775. The index_complete branch is implemented; the 300 s cap is supported by the phase-one controls finishing metadata indexing at 168-180 s. Metadata changed/deleted events activate bursts; relationIndex v1 reads flush pending publication and match cold maps. No derived classifications, lane semantics, daemon, or release behavior changed. Phase .1.2 historical misses and staging/deployment notes are resolved by its later deployment and Bryan's gate 9135cb8a decision (note #25): T2 is one-sided, candidate <= control+2. The 5+5 numerical results are correct: lanes 0; idle counts 10 vs 20; idle max 123 ms vs control p95 189; ledger CPU 25548.574 vs 74885.511 (-65.88%). Prior bob-cli-s9.19.3.1 and bob-cli-s9.19.3 are closed and their notes preserve earlier triage.

INTEGRATION: Reviewed every non-epic plugin commit since deebb8f4 through dcfbc0da (nested album/choice/field/Track and Schema Card work, Stats Strip inks, physical-key reorder, UI tests) and bob-cli drift through 3d82320a (albums/capture/print, vault-sync, release, project-cancel work). None changes the restored coordinator or its relation-index lifecycle; those fragments remain byte-identical from measured 189250b9 to dcfbc0da. The newer Track description implementation resolves the reported unit failure. No additional burst consumer migration is required in this epic; shared card-host refresh and editor gate work remain the explicitly scheduled .7.4/.7.5 siblings.

VERIFICATION: npm ci succeeded; 181/181 focused burst-refresh, relation-index, obsidian-perf, repeat-runner, lane-trace, and Track Card tests pass on dcfbc0da. npm run validate passes (generated bundles current, inventory current, 12/12 manifests valid). No source changes were made by this lander. just check-full was not run. sase bead epic-symbols bob-cli-s9.19.7.3.1 lists no entries; bob-cli has no symvision recipe and bob-plugins has no Justfile.

REMAINING EPIC WORK: Source-level VM reproduction proves already-ready and never-ready pages both produce all-null indexMilestones. The raw comparison file:explicit:e10ac32996ad695afe27c8cd has null Dataview readiness in control 1/5 and candidate 1/4/5. Report file:explicit:3d0b50d996378e3558afcf0e incorrectly interprets these as ready-before-window; complete-index eligibility and >=10 s settling are unproven in five samples. Also file:explicit:5f87d4995359d549157b6179 proves the unmodified candidate crashes 2/2; the passing gesture is only a one-property Gaps probe, not final candidate acceptance. Candidate sample 5's absent watcher log is not by itself a bad sample: audited waitForPlugins requires expected plugins at startup/reload; persist counts in the next aggregate rather than relying on a watcher. These gaps are retained as epic acceptance/integration work in validated medium tale sase_plan_burst_acceptance_proof.md. This epic and parent phase bob-cli-s9.19.7.3 remain open.

ALL FIVE PROPOSED FOLLOW-UP OUTCOMES (sase_new_task used; all-status targeted searches, all 73 tasks created in the last week, all 21 active epic scopes, and plausible child/task records reviewed):
1. Proposing bead bob-cli-s9.19.7.3.1.2 note #2, control count variance/calibration: declined as already addressed by five 2+2 rounds, the 5+5 sample size, and Bryan's explicit one-sided T2 decision in note #25. No new feature/test task.
2. Same bead note #3, freshness-status-bar lane: declined after note #4's attribution diagnosis (45.6/58 ms GC, about 5 ms lane work) and later zero lane-attributed medians. No evidence supports moving lane timing to dodge unrelated GC, and no new task is warranted.
3. Same bead note #24, Track Card assertion at line 247: declined as fixed. That exact test and all 181 focused tests pass at dcfbc0da; bob-cli-ur note #3 independently reports its 51/51 Track Card suite passing. No stale CI task.
4. Proposing bead bob-cli-s9.19.7.3.1.3 note #4, Gaps block-decoration crash: created medium bug bob-cli-uy with the proposing bead, exact source/CM guard, 2/2 real-Obsidian reproduction, impact, and file:explicit:5f87d4995359d549157b6179. Related links to bob-cli-tl (distinct caret/cache repair) and bob-cli-s9.19.7.5 (future shared renderer perf work). No active epic caused this da3fc66b/f2618176 defect. The acceptance tale integrates its repair so actual candidate gestures can complete.
5. Same bead note #6, missing upward phase auto-close documentation: created small memory task bob-cli-uz with both close IDs/time and the proposed correction. No memory edited; routed via sase_memory_write.

Earlier basename/tree follow-ups remain tracked by bob-cli-uh and bob-cli-ui, read and not duplicated. The phase-one basename bucket alone does not identify a new distinct defect or justify an independent reproduction claim. Preserve bob-cli-s9.19.3.1 note #2 outcomes in final corrected closeout. Newly found readiness ambiguity is caused by this epic and stays in the tale, not a task. The tale must perform this epic's symbol cleanup/normal close/symvision-if-present/plan-done and then parent phase .7.3 close itself, without waiting for its own future commit or using force.

[2026-12-06T17:41:54Z · bob-cli-s9.19.7.3.1.land] Final lander bookkeeping: reopened bob-cli-s9.19.7.3.1.3 with the two explicit acceptance gaps; parent phase bob-cli-s9.19.7.3 has the blocker and handoff note. Closed stale task bob-cli-uo normally because epic commit 1a0ef775 already fixed its duration vector and the focused suite passes. New tasks bob-cli-uy and bob-cli-uz are ready; the former is linked to the distinct prior Gaps repair and upcoming renderer performance phase. The medium tale passed validate --explain/edit/revalidate and includes all required normal closeout steps.

[2026-12-07T13:04:34Z · bob-cli-s9.19.7.3.1.land] LANDED (bob-cli-s9.19.7.3.1 land, 2026-12-07). Goal met: cold-index metadata starts refresh bursts again, and one matched 5+5 lane-traced background profile with both builds fully indexed inside the window passes all four burst_bar targets. bob-cli-s9.19.3.1 and bob-cli-s9.19.3 are closed and now carry corrective evidence.

SOURCE AUDIT (bob-plugins). Read every child and note, the epic plan, the tale burst_acceptance_proof.md, and the epic commits deebb8f4, b1937aff, b0157f3d, 1a0ef775, 2c386ec2, and 1510efde. b0157f3d reverts the activationAllowed gating. 2c386ec2 adds:
- explicit readiness signals: ready-before-window, ready-in-window, not-observed-ready, unavailable, and absent;
- assessCompleteIndexReadiness: metadata and installed Dataview need affirmative readiness; null never qualifies; at least 10 s settle;
- acceptanceReadiness: 19 enabled, expected, and loaded plugins per sample;
- Gaps ghost rows moved into a StateField; the ViewPlugin no longer emits block decorations.
1510efde and 8ec424f1 (not epic) fix and guard the projectLifecycle mixin install. Decisions honored: idle_window = index_complete (300 s window); burst_bar = matched_control with Bryan's one-sided count (gate 9135cb8a). Gaps decorations stay read-only, with no ledger math changes, no daemon, and no release edits.

DRIFT / INTEGRATION. bob-plugins 8ec424f1..2138f159 has 21 commits (album schema, Track Card, gap-notes claim/picker, empty-row paint, refReparent API). Fragments 169 burst, 171 relation-index lifecycle, 225/226 freshness, 278e Gaps paint, and all profiler scripts are byte-identical to 8ec424f1. The two 170-lifecycle edits only add a command and an API slot. Empty-row ghost suppression (f99fe6f1) flows through the shared gapSectionPaintModel, so the StateField honors it. bob-cli has 51 commits since the epic started (gap-notes empty bullets, ref reparent/scan, projects cancel); none touch bursts, the profiler, or plugin sync. Lander fix, part of the epic work: the epic's own real-Obsidian Gaps ghost regression in scripts/obsidian-editor-viewport-e2e.cjs failed on every default (today) run. Seeding today's default stats key redirected the day to a range key, so no ghost painted. It failed identically on 8ec424f1. Now it seeds until the request key is stable, and docs/develop/validation.md documents BOB_BIN plus the Gaps check. Passes end to end on 2138f159 with BOB_BIN for fixture today and 2026-12-03: 27 rebuild comparisons, 0 unsupported shim calls, ghost rendered below its row, click received, source unchanged, 0 RangeError (file:explicit:b4793c874c2df9d679cf1c7a, file:explicit:955735984125e8b859ded48d). bob plugins sync deployed master bundles (3 copied, no -F).

VERIFICATION. Focused tests: 184/184 pass (burst-refresh 15, gap-section 21, relation-index 20, viewport-e2e unit 6, lane-trace 6, perf-repeat 19, obsidian-perf 71, project-lifecycle 5, plugin-build 21). npm run validate: 12/12. npm test: 11597/11604; the only failure is the pre-existing bob-cli-vh. docs:check: site build, lychee, and search smoke OK; its later bob-cli cargo build fails on the unrelated bob-cli-vf break (below). just check-full was not run. No bob-cli source changed.

READINESS PROOF AND TARGETS (RUN 6, monitor qmmpnb7g1gp8). Candidate 8ec424f1 clean (ledger main 9956c016) vs a coordinator-off control (one line removed, main 5db5f4b7). Frozen input d7519215, bob 0.7.0 7a187f98, Obsidian 1.15.1, fixture 2026-12-03, 300 s window. Eligibility 10/10: metadata ready-in-window in all 10; Dataview ready-in-window in 9 and ready-before-window in 1; settle 117.6-128.2 s control and 202.4-211.2 s candidate; 19/19/19 plugins. Re-scored by the lander from raw JSON:
- T1 lane median 0 [0,0,0,0,0]: PASS.
- T2 idle count 10 [7,10,9,10,10] vs control 13 [13,11,18,12,14], one-sided <= 15: PASS.
- T3 idle max median 116 vs control p95 187: PASS.
- T4 idleCpu:bob-ledger-tools 25034.4 vs 71306.0 (

… and 2293 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md) | [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@2c386ec`](https://github.com/bobs-org/bob-plugins/commit/2c386ec21a5c93da6c3fe75723ee7b52e55bd622) | fix(bob-plugins): prove index readiness and render gap ghosts | [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) | 2026-12-06 13:19:17 EST |
| bob-plugins | [`bob-plugins@1510efd`](https://github.com/bobs-org/bob-plugins/commit/1510efded004723cd9a3ec5e93bad0c533b0bc8c) | fix(ledger-tools): install project lifecycle API mixin | [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) | 2026-12-06 13:44:30 EST |
| bob-plugins | [`bob-plugins@2e957a1`](https://github.com/bobs-org/bob-plugins/commit/2e957a1d2746a77d3de35878e49eb66e81d2b293) | test(editor-viewport): seed the Gaps ghost report under a stable request key | [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) | 2026-12-07 08:06:13 EST |
| bob-cli--plans | [`bob-cli--plans@9e66204`](https://github.com/bobs-org/bob-cli--plans/commit/9e662048f4c703fbe67c422308d859362a1f87e7) | chore(plans): mark burst\_index\_tail\_acceptance done | [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) | 2026-12-07 08:07:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.2][1] | Check parent epic notes for T2 calibration decision | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.3--2][2] | matched-closeout: epic status, children and commits for close notes | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][3] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land--2][4] | Read matched acceptance closeout evidence and current task notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.land.md

<!-- sase:referenced-by:end -->
