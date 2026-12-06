# Bead: bob-cli-s9.19.7.3.1 — Measure the cold-index tail fairly, restore cold-index coalescing, and pass burst acceptance

[Bead Pages](../README.md) / [bob-cli-s9.19.7.3](bob-cli-s9.19.7.3.md) / bob-cli-s9.19.7.3.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md) · **Assignee:** `bob-cli-s9.19.7.3.1.land`
**Created:** 2026-12-05 12:22:18 EST
**Plan:** [202612/burst\_index\_tail\_acceptance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/burst_index_tail_acceptance.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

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

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.land.md) | [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@2c386ec`](https://github.com/bobs-org/bob-plugins/commit/2c386ec21a5c93da6c3fe75723ee7b52e55bd622) | fix(bob-plugins): prove index readiness and render gap ghosts | [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) | 2026-12-06 13:19:17 EST |
| bob-plugins | [`bob-plugins@1510efd`](https://github.com/bobs-org/bob-plugins/commit/1510efded004723cd9a3ec5e93bad0c533b0bc8c) | fix(ledger-tools): install project lifecycle API mixin | [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) | 2026-12-06 13:44:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.2][1] | Check parent epic notes for T2 calibration decision | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.3--2][2] | matched-closeout: epic status, children and commits for close notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.3.md

<!-- sase:referenced-by:end -->
