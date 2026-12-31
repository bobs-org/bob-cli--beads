# Bead: bob-cli-1au.1 — Duplicate a task into the capture draft

[Bead Pages](../README.md) / [bob-cli-1au](README.md) / bob-cli-1au.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1au--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1au.md) · **Assignee:** `bob-cli-1au.1.land`
**Created:** 2026-12-29 21:56:32 EST · **Closed:** 2026-12-31 01:44:14 EST
**Plan:** [202612/duplicate\_task\_from\_capture\_panel.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/duplicate_task_from_capture_panel.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/duplicate_task_from_capture_panel.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/duplicate_task_from_capture_panel.md

<!-- sase:links:end -->

## Description

Command-D in the Mac capture panel copies a selected task's words, notes, drawers and requirements into the draft in one undoable step, and nothing already typed changes.

## Notes

[2026-12-31T05:54:19Z · bob-cli-1au.1.land] Landing, first pass. Read the plan, both phases, both notes and all three commits (bob-cli 13d76bf76, fbafb59a5; bob-mac-capture 2e50ad52); the picker_scope_record decision was followed. No NO COMMIT notes and no epic symbols. bob-cli CI is green at ffaf0708a. PROPOSED FOLLOW-UP from .1.1 (task merge minute flake): already bob-cli-1af, corroborated there with +1. Integration gap found: Control-G Return (send one item, keep the rest) landed on the Mac while this epic was open, and capturing one item cleared every Duplicate exclusion, so a copy still in the draft was flagged against its own original. Fixed in bob-mac-capture (CaptureDuplicateExclusions.restore plus model wiring, a portable test, a hosted test, a docs line). portable-check (4280 tests) and docs-check pass; macOS CI is the remaining gate before closing.

[2026-12-31T06:44:14Z · bob-cli-1au.1.land--1] Verified the plan, both phases and their notes, the picker_scope_record decision, and commits 13d76bf76, fbafb59a5 (bob-cli) and 2e50ad52 (bob-mac-capture). No NO COMMIT notes and no epic symbols; this repo has no symvision recipe. Integration: Control-G Return landed on the Mac during the epic, and sending one item cleared the Duplicate exclusions, so a copy still in the draft was matched to its own original. Fixed with CaptureDuplicateExclusions.restore and model wiring, a portable test, a hosted test and a docs line. Portable checks and docs-check pass; pre-landing macOS CI passed every required job on these files (actions run 52912015149). The fix commits with this turn. Follow-ups: the one proposal (.1.1, task merge minute flake) was already bob-cli-1af and was corroborated there.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1au.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1au.1.land.md) | [bob-cli-1au.1](bob-cli-1au.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@55aa0b5`](https://github.com/bobs-org/bob-mac-capture/commit/55aa0b5052e191011d8e0d84f1b8fd23867d7743) | fix(capture): keep a copied task out of Similar tasks after another item is sent | [bob-cli-1au.1](bob-cli-1au.1.md) | 2026-12-31 01:45:23 EST |
| bob-cli--plans | [`bob-cli--plans@427cbfa`](https://github.com/bobs-org/bob-cli--plans/commit/427cbfa2e14a2471639dafc662cc16a3085b26c8) | docs(plans): mark the duplicate task plan done | [bob-cli-1au.1](bob-cli-1au.1.md) | 2026-12-31 01:45:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1au.1.1][1] | Check epic notes for phase scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1au.1.1/README.md

<!-- sase:referenced-by:end -->
