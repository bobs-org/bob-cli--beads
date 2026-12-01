# Bead: bob-cli-sd.5.1 — Complete capture moving-close composition and previews

[Bead Pages](../README.md) / [bob-cli-sd.5](bob-cli-sd.5.md) / bob-cli-sd.5.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.md) · **Assignee:** `bob-cli-sd.5.1.land`
**Created:** 2026-12-01 07:08:53 EST · **Closed:** 2026-12-01 11:30:54 EST
**Plan:** [202612/capture\_moving\_closes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_moving_closes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_moving_closes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_moving_closes.md

<!-- sase:links:end -->

## Description

Capture moves eligible dependents before cancel or complete, reports their consequences, offers note-local completion estimates, and passes all six accepted invariants so bob-cli-sd.5 can close.

## Notes

[2026-12-01T15:29:25Z · bob-cli-sd.5.1.land] LAND AUDIT / FOLLOW-UP TRIAGE (2026-12-01, HEAD 125ba7fc): Read epic and all four children, every note, accepted child/parent plans, research, governing decisions, implementation, and commits 78c9265b/733c2276/9dae9e68/125ba7fc. No child contains PROPOSED FOLLOW-UP entries. Phase .3 note #2 is only partly addressed: docs/capture.md explains implemented behavior, but capture-complete help omits dependents_estimate and docs/task-relations.md MD6/MD7 still say contract only. Rebuilt bob successfully. Reproduced remaining epic defects: (1) a four-file S1->S2->S3 chain with D initially depending on S1 refuses with capture move write ordering contains a cycle and leaves every fixture file unchanged; stage_changed_postimages records stale per-source total orders. (2) the existing same-note chain fixture returns the first moved D line as 8, but final D is line 11 (reported line 8 points to Third); refresh_dependents_lines runs before later items. These remain epic work, covered by a single medium repair tale that must finish this epic and parent phase bob-cli-sd.5. No standalone bug task created. Integration review: 7932d531 (after epic creation), 35522a4e cache changes, a9941940 named clock-pin reuse, 61887428 snooze docs, and 994c0cf4 glossary-card docs introduce no duplicate moving-close engine or missing consumer; preserve staged snapshot guards/read-only completion and clock-pin behavior. epic-symbols reports no entries; justfile has no symvision recipe. Separate discovered repeated Task Relation moving-close prose was triaged with /sase_new_task: no semantic duplicate of bob-cli-ar or bob-cli-bu, attached as DISCOVERED ISSUE to active parent epic bob-cli-sd / memory owner bob-cli-sd.10; no new task. No proposal was otherwise declined.

[2026-12-01T16:30:54Z · bob-cli-sd.5.1.land] Repair complete at 125ba7fc+uncommitted: cross-note S1->S2->S3 chain with D now commits (S3 before D before retired S1/S2, D waits on S3, both sources closed, each MOVED names its own target) for cancel and complete; shared dependent/target across sources and incidental mirror note commit without total order; opposite-effect refusal on retired S1 rolls back with zero file writes; same-note chain moved rows now report final line 11 (not stale 8) with every moved/stayed row verified against final bytes and task blocks, identical-title idless stays stay distinct via ordinals; capture-complete help now documents dependents_estimate and moving suffix and MD6/MD7/MD8 mark Rust capture/completion implemented (relate/Mac/plugin/enablement still contract-only) with CLI goldens regenerated; integration review shows no newer drift past 125ba7fc and no duplicate engine; gates: relations_dependents 32 passed, dependent_moves 39 passed, batch_move 2 passed, dependents_estimate 4 passed, just lint clean, cargo fmt clean, just docs-check 449 passed/1 skipped, sase tool run check exit 0 in 440992ms; follow-up triage unchanged with zero PROPOSED FOLLOW-UP and DISCOVERED ISSUE already attached to bob-cli-sd/bob-cli-sd.10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.1.land.md) | [bob-cli-sd.5.1](bob-cli-sd.5.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8df1f58`](https://github.com/bobs-org/bob-cli/commit/8df1f580f67ffee3fc359f01a972de6d76cc2e78) | fix(capture): repair moving-close cross-note ordering and final report lines | [bob-cli-sd.5.1](bob-cli-sd.5.1.md) | 2026-12-01 11:33:07 EST |
| bob-cli--plans | [`bob-cli--plans@6c3fee7`](https://github.com/bobs-org/bob-cli--plans/commit/6c3fee7bd68f49379be7cbb88f9d3f77bfda35df) | docs(plans): mark moving-close composition and landing repair done | [bob-cli-sd.5.1](bob-cli-sd.5.1.md) | 2026-12-01 11:33:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.5.1.2][1] | Need parent epic scope and design | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.2/README.md

<!-- sase:referenced-by:end -->
