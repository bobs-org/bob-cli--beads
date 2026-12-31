# Bead: bob-cli-1ar.1 — Capture just the item at the caret with Ctrl-G Return

[Bead Pages](../README.md) / [bob-cli-1ar](README.md) / bob-cli-1ar.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ar--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.md) · **Assignee:** `bob-cli-1ar.1.land`
**Created:** 2026-12-30 01:31:30 EST · **Closed:** 2026-12-31 09:52:46 EST
**Plan:** [202612/capture\_one\_item.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_one_item.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_one_item.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_one_item.md

<!-- sase:links:end -->

## Description

In a bulk draft, Ctrl-G then Return captures only the item under the caret, sends the usual notification, and leaves the panel open on the other items, ready to edit. No text is ever lost and no other item changes meaning.

## Notes

[2026-12-31T11:54:16Z · bob-cli-1ar.1.land] DISCOVERED ISSUE (bob-cli-1ar.1 land agent): capture-split lets a new #agent task cross a change to today's ledger. decisions:agent-tasks-land-in-today (2026-12-27, before the split) links such a task under the first open untimed Pomodoro of its type, but reach.rs marks TaskTag as never touching Pomodoros. Reproduced on 10762f23f with a scratch CLI test in the agent_links.rs vault: day `[*] (09:30 - 10:30) - WORK`, `[ ] () - FIX`, draft `=fix`, blank line, `@work^ship Ship it %o:agent`. bob capture-split on item 2 exits 0. The whole draft links work^ship under the next untimed FIX; sending item 2 first puts the link inside the FIX session that =fix starts. `x` and `+2` above gave the same day note either way.

[2026-12-31T11:54:27Z · bob-cli-1ar.1.land] LAND TRIAGE (bob-cli-1ar.1 land agent) of every PROPOSED FOLLOW-UP:
- 1ar.1.1 #1 september_shaped_vault flake: duplicate, +1 on bob-cli-gz.
- 1ar.1.1 #5 extra backlink and ID when a later capture finishes the same task: declined. The draft was never recorded and five shapes failed to reproduce it. Two separate bob captures behave this way without the split, and docs/capture.md and the decision record already state the limit.
- 1ar.1.2 #1 Shift-Left timeout: duplicate, +1 on bob-cli-171. aff4a3d8 carries a fix.
- 1ar.1.2 #2 200 ms sleep in testBlankDraftSlashAsksOldBobAndStaysLiteralWithoutAPicker: new flake task bob-cli-1bh.
- 1ar.1.3 #1 untested Restart during a one-item write, and a saved template's link while rows remain: epic work, because the plan asks for tests of both tables. Goes into the landing tale.
- 1ar.1.4 #1 docs-check cache clone without a lock: new bug task bob-cli-1bg, related to bob-cli-12s and bob-cli-zw.
No child has a NO COMMIT note. epic-symbols lists none. bob-cli's red macOS unit job is bob-cli-14e and was red before this epic (da0cc5ce4).

[2026-12-31T14:52:46Z · bob-cli-1ar.1.land--1] Landing review and finish_one_item_capture tale verified and complete. Verification: bob-cli sase tool run check (0b84d8056decaefa8d3aaa1561f46584: 19,100 passed, 0 failed, 6 ignored) and just docs-check (all implemented gates passed; offline lychee 130,461 OK / 0 errors; 449 doc unit tests passed / 1 skipped); bob-mac-capture swift-format lint (0 warnings), just check-scripts (221/221 passed), just portable-check (3,640/3,641 passed; sole failure is pre-existing known Linux Swift 6.4 bug bob-cli-1a0, CaptureRecordTests.testGeneratedRecordParseFixturesHaveDisjointSpans), and green Scripts/macos-ci-check (monitor kxe8y289cmyf, tree 4529c3db48362025dede7c6143e6f430fe31cc24, https://github.com/bobs-org/bob-mac-capture/actions/runs/52974603986, required jobs macos and scripts passed). epic-symbols: none; just symvision: absent. LAND TRIAGE outcomes: 1ar.1.1 #1 duplicate +1 bob-cli-gz; 1ar.1.1 #5 declined as normal two-capture behavior documented in docs/capture.md and decisions:one-item-leaves-through-bobs-split; 1ar.1.2 #1 duplicate +1 bob-cli-171 (fix aff4a3d8); 1ar.1.2 #2 new flake bob-cli-1bh; 1ar.1.3 #1 fixed in this tale (testRestartWaitsForTheWrite, testASavedTemplateKeepsItsLinkWhileRowsRemain, fake-bob %t support); 1ar.1.4 #1 new bug bob-cli-1bg (related bob-cli-12s, bob-cli-zw); landing review #agent split_order bug and docs fixed in this tale.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ar.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.1.land.md) | [bob-cli-1ar.1](bob-cli-1ar.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c5d320e`](https://github.com/bobs-org/bob-cli/commit/c5d320e357c8a8695291f45123da7e30f49bdd8d) | fix(capture-split): refuse reordering #agent tasks across Pomodoro changes | [bob-cli-1ar.1](bob-cli-1ar.1.md) | 2026-12-31 09:54:43 EST |
| bob-mac-capture | [`bob-mac-capture@37f23ce`](https://github.com/bobs-org/bob-mac-capture/commit/37f23cefbbf6fdd7569152d802084bebdec40127) | test(capture): cover restart during one-item write and saved template link | [bob-cli-1ar.1](bob-cli-1ar.1.md) | 2026-12-31 09:55:22 EST |
| bob-cli--plans | [`bob-cli--plans@e04da32`](https://github.com/bobs-org/bob-cli--plans/commit/e04da326261626352a8d395651b506079afcebbd) | docs(plans): mark capture\_one\_item epic plan done | [bob-cli-1ar.1](bob-cli-1ar.1.md) | 2026-12-31 09:55:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ar.1.2--2][1] | Identify approved plan for held-draft verification | 1 |
| read-by | [agent:bob-cli-1ar.1.5][2] | Need parent epic context and sibling phase status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.5/README.md

<!-- sase:referenced-by:end -->
