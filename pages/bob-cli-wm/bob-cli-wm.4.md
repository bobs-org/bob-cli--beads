# Bead: bob-cli-wm.4 — Mac presents task-home scoped menus with crumbs, summaries, and hints

[Bead Pages](../README.md) / [bob-cli-wm](README.md) / bob-cli-wm.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8w.plan.md) · **Assignee:** `bob-cli-wm.4` · **Size:** medium
**Created:** 2026-12-10 09:09:12 EST · **Closed:** 2026-12-10 15:35:20 EST
**Plan:** [202612/task\_home\_route\_scopes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_home_route_scopes_1.md)

## Description

mac-home-rows: after bob-cli-we.5 and we.6 land, bob-mac-capture decodes the new kinds and header fields additively, renders breadcrumb, summary, and role badge in place of the filename line, shows empty states with broader-digit hints and the legend, verifies absorption on segment overtype, and passes exact-SHA macOS CI.

## Notes

[2026-12-10T20:34:55Z · bob-cli-wm.4] PROPOSED FOLLOW-UP: Measure the Mac app-side scoped-menu lanes in a real GUI session — no agent can drive the Bob Mac Capture GUI, so keystroke-to-menu and picker-first-open for @4-@7 (header, legend, crumb rows) are unmeasured in the app. Only the bob subprocess lane was measured on the M1 over SSH (read-only, temp config/cache, live vault, 20 runs + 3 warmup): every lane is ~155 ms p50 / 161-176 ms p95, including unscoped @ (154.9/163.7) and @1-@3; @4 154.6/161.6 (38 rows), @5 155.8/175.8 (27), @6 156.7/163.4 (47), @7 154.8/162.4 (18), @6sase 155.6/167.0, @7cash 154.5/168.7. Scoping adds nothing measurable at p50 (within ~2% of @), but the process+snapshot floor exceeds the 50 ms Mac p95 budget for every lane, scoped or not.

[2026-12-10T20:35:02Z · bob-cli-wm.4] PROPOSED FOLLOW-UP: Fix the bob-mac-capture RenderFixtureWriter harness — (1) CompletionList renders blank because ImageRenderer leaves ScrollView content empty (the existing alias-tip-route-* renders show an empty list too), and (2) light-appearance renders invert hierarchical styles (.secondary draws black and .primary gray; e.g. the we.5 ALBUMS header and every row stem), probably because colorScheme is set without an aqua NSAppearance. CaptureHomeRouteScopeDesignTests works around (1) by drawing the header plus CompletionRow (now internal) in a flat stack; dark renders read correctly.

[2026-12-10T20:35:20Z · bob-cli-wm.4] mac-home-rows done in bob-mac-capture (uncommitted tree on daf566df; committed by this turn). Decode: route_scope.description/broader/legend and candidate role decode additively (try? decodeIfPresent); leaf/root/project/area kinds decode on the existing String types; older Bob (frozen route-scope-* fixtures, bob 91f1a2dd) renders exactly as we.5/we.6 (presentation, a11y label, and row content asserted equal). Header: Bob label title + description subtitle + one-line digit legend (typed digit semibold/primary), all from Bob JSON, no Swift kind table (new CaptureRouteScopeMenuHeader). Rows (home_row_detail=yes): stem primary, middle-truncated; breadcrumb (dev › sase) replaces the filename line, redundant stem.md dropped on top-level homes; summary as 1-line dim detail; kind/status badges unchanged; outlined ROOT pill only when role=root differs from the scope kind (so @6 only; never @5; leaves never). Empty state keeps the list open with "No leaf projects match “xyz”" + "Try @6 for Projects" from broader. Absorption: confirmed we.6 is driven only by Bob overtype on continuation-less rows, per-character case-insensitive; proved for leaf segment (@4mon→itor), -/digits (@4post→-2027), _ (@4job→_email_recruiters), root (@5d), project (@6g), area (@7c). Safety: hosted tests for peel-without-re-expand, Cmd-Z, armed Tab after grace, held Return never submitting, caret move, delayed and reordered (slow @4mo) replies, rapid .-then-4mon. VoiceOver: filter label+description, rows speak stem, under <crumbs>, kind/status, <role> role, summary. Fixtures: Scripts/generate-home-scope-fixtures.sh from real bob-cli 2687e202 (deterministic rerun), fake-bob FAKE_BOB_ROUTE_SCOPE=home|home-expand. Verified: athena just portable-check (3358 tests, 0 failures); Mac scratch bundle.sh + typecheck-tests PASS; just docs-check PASS (capture-panel.md 5998/6000 words); just check-scripts PASS; Scripts/macos-ci-check run 48636026294 (snapshot c1ef8e75) all green: Lint, Build, Test 6320 tests 0 failures, Bundle, Verify, Launch smoke, Install. Earlier attempts: 2 runs never acquired a hosted macOS runner (GitHub capacity), 1 run failed only the 2 pre-existing CaptureRecordPanelTests fixed on master by daf566df. Renders reviewed (dark correct; light harness inverts styles, see follow-up). Mac installed bob knows leaf (probe) but returns no auto_apply for @7cash/@4mon (pre-wm.2 build) — wm.5 host probes. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-we.5](../bob-cli-we/bob-cli-we.5.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-we.6](../bob-cli-we/bob-cli-we.6.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-wm.2](bob-cli-wm.2.md) ✓ · ⧖ 2026-12-10
- **Blocks:** [bob-cli-wm.5](bob-cli-wm.5.md) ✓ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-wm.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.4/README.md) | [bob-cli-wm.4](bob-cli-wm.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@18f8b44`](https://github.com/bobs-org/bob-mac-capture/commit/18f8b442c92bda45d6653b20b965cdd05aac6c9a) | feat(capture): present task-home route-scope menus with crumbs, summaries, and hints | [bob-cli-wm.4](bob-cli-wm.4.md) | 2026-12-10 15:36:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.6][1] | Check sibling Mac phase scope to avoid conflicting route-row presentation changes | 1 |
| read-by | [agent:bob-cli-wm.4][2] | Check for notes from earlier agents on this phase | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.4/README.md

<!-- sase:referenced-by:end -->
