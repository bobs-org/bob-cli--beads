# Bead: bob-cli-s9.19.3.1 — Remove the burst coordinator's idle Long Tasks at their measured source

[Bead Pages](../README.md) / [bob-cli-s9.19.3](bob-cli-s9.19.3.md) / bob-cli-s9.19.3.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md) · **Assignee:** `bob-cli-s9.19.3.1.land`
**Created:** 2026-12-04 12:33:16 EST
**Plan:** [202612/burst\_long\_task\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_long_task_remainder.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/burst_long_task_remainder.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:15575a3da72589300a9ef251 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_long_task_remainder.md

<!-- sase:links:end -->

## Description

The background profile shows no idle Long Tasks from burst-coordinator lanes, and its Long Task count matches a coordinator-disabled control in the same run, so bob-cli-s9.19.3 can close.

## Notes

[2026-12-04T21:04:09Z · bob-cli-s9.19.3.1.land] LAND AUDIT / REMAINING WORK: Read the epic (no prior own notes), all notes on children .1/.2/.3, parent phase bob-cli-s9.19.3 notes #1-#9, approved plan:202612/burst_long_task_remainder.md, the containing plan, and governing decision records. Verified bob-plugins implementation commits 7df35a63 and 90187e52 against current source at 9ff8e387: TasksDate/recurrence/invalid-date signature support, incremental per-note evaluation, external direct/bypass/sliced lane tracing, sanitized attribution, matched identity enforcement and aggregate metrics are implemented. Independently ran 100 focused freshness/profiler tests: all passed. Generated plugin bundles pass build-plugins.mjs --check. Read diagnostic file:explicit:1dfd12d27b10852c22f8000f and matched comparison file:explicit:17c29306311995cb6ab77a86. The measurement phase completed its work but only 1/4 acceptance targets passes: final lane Long Task median 10 versus required 0, total 26 versus control 10 (allowed +/-2), maximum median 395 ms versus control p95 385, idle ledger CPU -34.39% (pass). These failures remain epic work; no epic or parent closure and no done plan status. The matched_control DECISION remains binding. Source changes honor read-time freshness/status semantics, add no daemon, and touch no release version/changelog. Integration review: non-epic plugin commits since the first epic commit are ce4d7528 and 9ff8e387 (Track Card rendering and UI acceptance); also inspected in-window Track commits 2d01b203/e8fb1e62 through the implemented tree. Later CLI commits b6c3fdbb and 0af091a4 concern capture aliases/glossary. No direct feature integration patch was needed; new acceptance must use the current combined plugin build and reconcile the documented concurrent-deploy drift. epic-symbols currently reports no entries; neither checkout has a symvision recipe. A medium tale will cover only freshness build cost, attribution and repair of the remaining coordinator-caused gap, strict matched remeasurement, and this epic plus parent-phase closeout.

[2026-12-04T21:06:02Z · bob-cli-s9.19.3.1.land] FOLLOW-UP TRIAGE (completed by the lander before proposing the tale): Used /sase_new_task, searched all statuses, swept all 78 tasks created in the last week, inspected active epic scopes and the plausible bob-cli-kn / bob-cli-ri / bob-cli-s9.19 / bob-cli-s9.19.4 records. (1) Child bob-cli-s9.19.3.1.1 note #2 (freshness signature cost) and child .2 note #2 (freshness lane Long Tasks) describe the same unmet acceptance requirement: retained as epic work in the remaining tale, no separate task. Child .3 note #1 reports failed acceptance rather than resolving these proposals. (2) Parent bob-cli-s9.19.3 note #1 (fresh-checkout npm setup): declined as already documented; current bob-plugins AGENTS.md explicitly requires npm ci after checkout/lock changes, and npm ci succeeded before the focused tests. (3) Parent note #5, proposed by bob-cli-s9.19.3.1.3: created medium bug bob-cli-uh. Independent 9ff8e387 harness reproduction gives 100 full basename rebuilds / 650000 path visits for 100 existing-path metadata edits among 6500 notes. Code predates the epic (4ef761a6e). Related bob-cli-kn covers one final warmUp endBatch tail, so it is not the same event-path defect; linked as related. (4) Parent note #6, same proposer: created medium bug bob-cli-ui. Independent 250-node tree reproduction gives 2500 parent-link resolutions for 10 unchanged-node events with generation unchanged. Code predates the epic (9317ce32d). Read the downstream card-refresh plan: bob-cli-s9.19.4 coalesces cabinet callbacks and delayed rebuilds, not this direct tree-model handler; linked as related without a dependency. Evidence for both tasks: file:explicit:15575a3da72589300a9ef251. (5) Parent note #7 (relationIndexApplyFile continuation batching): declined as a separate task because the proposed continuation pile-up is explicitly unverified. Retained the stack as a diagnostic candidate in the epic remainder; fixing any measured coordinator-caused excess remains epic work. (6) Parent note #8 (one approximately 63 ms bank spawn): declined as a new task. The unlocked-load diagnostic shows one synchronous process setup, not an unnecessary request or repeated-spawn defect, and the matched report cannot assign it a count. Delaying required visible data or introducing a resident process is not justified by this evidence. bob-cli-ri already tracks unnecessary workspace-event revalidation, but no evidence ties this particular spawn to that trigger, so no false +1. (7) Parent note #9 (non-lane attribution/control excess): retained as epic work because total Long Task acceptance still fails; the tale must explain and fix the coordinator-caused gap and cannot waive the target as unrelated indexing. Dataview stacks alone do not justify another task or plugin change. No additional proposals were found. Preserve all these outcomes in the eventual close note.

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

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md

<!-- sase:referenced-by:end -->
