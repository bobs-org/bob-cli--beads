# Bead: bob-cli-we.6 — Mac applies route-scope expansions

[Bead Pages](../README.md) / [bob-cli-we](README.md) / bob-cli-we.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8u.plan.md) · **Assignee:** `bob-cli-we.6` · **Size:** medium
**Created:** 2026-12-09 15:39:00 EST · **Closed:** 2026-12-10 12:46:23 EST
**Plan:** [202612/capture\_digit\_route\_scopes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md)

## Description

mac-scope-expand: bob-mac-capture extends the expansion allowlist to scoped route responses, reuses arm, peel, undo, and Return grace, absorbs notebook overtype, underlines accelerators.

## Notes

[2026-12-10T14:14:20Z · bob-cli-wm.1] A sibling epic (bob-cli-wm) adds leaf, root, project, and area route-scope kinds whose rows, like notebook rows, have no continuation. Please express overtype eligibility as a "row has no continuation" predicate rather than kind == notebook or an exhaustive kind switch. We will widen it in home-expand/mac-home-rows (bob-cli-wm.2 / bob-cli-wm.4).

[2026-12-10T17:45:30Z · bob-cli-we.6] PROPOSED FOLLOW-UP: Mac-measured latency for route-scope expansion — Scripts/capture-perf-report reads signposts from interactive typing in the installed app, which needs route scopes enabled (bob-cli-we.7) and an install on the Mac that agents must not do; measure typeExpansionApplied for @1z/@2py/@3s plus the album/prose continuation menu open against the 50 ms keystroke / 100 ms first-open lanes (same gap as bob-cli-we.4 #3 and bob-cli-we.5 #2).

[2026-12-10T17:45:36Z · bob-cli-we.6] PROPOSED FOLLOW-UP: bob-mac-capture docs/capture-panel.md is at 5996/6000 bob-docs words after this phase (route-scope expansion bullet, offset by tightening the @/separator rewrite-lane prose) and docs/keyboard.md at 5997/6000 — split the Inline completion section into its own page before the next addition (corroborates bob-cli-we.5 #3).

[2026-12-10T17:45:43Z · bob-cli-we.6] PROPOSED FOLLOW-UP: a fast `.1z` typed before bob answers the item-start `.` -> `@` alias stays literal — the typed `1` retires the in-flight rewrite (invalidateRewrite), like a paste, so nothing expands; consider holding input until the item-start alias reply (holdInputUntilRewrite) so very fast typists still reach the scope. Pinned by CaptureRouteScopeExpansionHostedTests.testDotTypedFasterThanItsAliasStaysLiteral; `.` then `1z` after the alias lands expands (testDotAliasThenRapidOneZExpandsThroughTheAlias).

[2026-12-10T17:45:50Z · bob-cli-we.6] PROPOSED FOLLOW-UP: bob-mac-capture macOS CI still fails 2 pre-existing record tests on master 42776c64 + this phase (run 48601364550): CaptureRecordPanelTests.testRecordTaskPickerShowsAddBlockIDAndCancelsBackToPicker and testRecordTaskPickerYieldsToChipThenRestoresCard (the remainder of bob-cli-we.5 #1 five; e44099e2/42776c64 fixed the other three). Separately, master 42776c64 did not compile its test target (CaptureRecordPanelTests.testAssistChainAcceptsStatusCategoryLocationThenSubmitsOnce used try XCTUnwrap without throws; master run 48591867651) — this phase commit carries the one-token `async throws` fix so CI can run tests.

[2026-12-10T17:46:23Z · bob-cli-we.6] Verified mac-scope-expand in bob-mac-capture (on master 42776c64): CaptureTypeExpansionContext.admits/isRouteScope allowlist route context + route_scope (grammar>=46; bare route still rejected); CaptureTypeExpansionPlan applies Bob bytes with continuation cursor, no lead, absorbableOvertype = Bob overtype only when the row has no continuation (row-has-no-continuation predicate, not kind); album/prose expansion follows Bob continuation into record/section menu (asks Bob, never warm cache); notebook absorbs thon; arm/peel/undo/Return grace/held Return/zero-debounce reused; continuation arms own Tab/Return only inside the grace, Return grace outranks the Record Card, held Return resolves as Tab when a continuation expansion lands (fixes submit after slow continuation). Scoped rows lead with the stem and underline Bob accelerator at stem start or first segment. Real-bob fixtures (91f1a2dd, route_scope_expand unique) via Scripts/generate-route-scope-fixtures.sh. athena swift build+test 3341 pass (13 new CaptureRouteScopeExpansionTests); Mac scratch bundle.sh + typecheck-tests pass; macos-ci-check run 48601364550: Lint+Build ok, all 16 CaptureRouteScopeExpansionHostedTests + router test + existing route-scope/type-expansion/dot-alias suites pass; Test red only on 2 pre-existing CaptureRecordPanelTests task-picker tests (follow-up noted); commit also carries one-token async throws fix for master test-target compile break. docs-check green (capture-panel.md 5996/6000). epic-symbols empty.

## Dependencies

- **Depends on:** [bob-cli-we.4](bob-cli-we.4.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-we.5](bob-cli-we.5.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-we.7](bob-cli-we.7.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wm.4](../bob-cli-wm/bob-cli-wm.4.md) ◐ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-we.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.6/README.md) | [bob-cli-we.6](bob-cli-we.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@21a9d9b`](https://github.com/bobs-org/bob-mac-capture/commit/21a9d9b161c60ae35ea2883cc14cb38fc00b7427) | feat(capture): apply route-scope expansions | [bob-cli-we.6](bob-cli-we.6.md) | 2026-12-10 12:47:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.5][1] | Check sibling/dependency status and notes (grammar revision, wire contract) | 1 |
| read-by | [agent:bob-cli-we.6][2] | Need the phase scope and design file | 1 |
| read-by | [agent:research.8w.cdx][3] | Identify exact remaining predecessor work for a minimally blocked filter epic | 1 |
| read-by | [agent:research.8w.cld][4] | Check in-progress route-scope phase status to plan parallel @4-@7 epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.cld/README.md

<!-- sase:referenced-by:end -->
