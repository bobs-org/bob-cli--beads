# Bead: bob-cli-we.5 — Mac defers scoped routes to bob and presents scoped menus

[Bead Pages](../README.md) / [bob-cli-we](README.md) / bob-cli-we.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8u.plan.md) · **Assignee:** `bob-cli-we.5` · **Size:** medium
**Created:** 2026-12-09 15:39:00 EST · **Closed:** 2026-12-10 09:13:37 EST
**Plan:** [202612/capture\_digit\_route\_scopes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md)

## Description

mac-scope-menus: bob-mac-capture cachedRouteCompletion defers on route_scope spans, decodes route_scope, shows kind header, empty state, prose badge, and continuations behind the grammar gate.

## Notes

[2026-12-10T14:13:11Z · bob-cli-we.5] PROPOSED FOLLOW-UP: bob-mac-capture master macOS CI is red on 5 hosted tests unrelated to route scopes — CaptureModifierAliasTests.testRecordNoteCommaRestoreAndA9StatesUseRealBobReplies and CaptureRecordPanelTests.{testRecordNoteEmptyWikilinkReplyDoesNotOpenACompletionList, testRecordNoteEmptyWikilinkReplyEscapeDismissesCard, testRecordTaskPickerShowsAddBlockIDAndCancelsBackToPicker, testRecordTaskPickerYieldsToChipThenRestoresCard}; identical on base ad102494 (run 48551027544) and this phase snapshot (run 48557980210), red since 916b3f7b; while red, CI skips Bundle, Launch smoke, and Install steps; no task bead tracks it.

[2026-12-10T14:13:18Z · bob-cli-we.5] PROPOSED FOLLOW-UP: Mac-measured latency for scoped route menus — @1/@1z/@2py/@3s now always ask bob capture-complete (process spawn) instead of the warm route cache, by design; measure Mac p95 against the 50 ms keystroke / 100 ms first-open lanes (same gap as bob-cli-we.3 note #1; no Mac session ran here).

[2026-12-10T14:13:25Z · bob-cli-we.5] PROPOSED FOLLOW-UP: bob-mac-capture docs/capture-panel.md sits at 5998 of its 6000-word bob-docs budget after this phase (route-scope sentence plus a tightened neighbor) — split the inline-completion section into its own page before the next addition.

[2026-12-10T14:13:37Z · bob-cli-we.5] Verified mac-scope-menus in bob-mac-capture (on master ccc1f814): cachedRouteCompletion defers route_scope spans and scoped-row continuation drafts to bob (bare @1 no longer answers sase_blog_v1_draft); route_scope decoded with decodeIfPresent, unknown kind "prose" decodes; kind header, empty state, Prose badge/doc icon, route tint for the span; presentation gated on CaptureGrammarGate.routeScopeRevision 46; album accept keeps caret after / and opens bob record_target (leading and trailing), prose accept inserts stem# and opens the section menu, notebook inserts stem. Fixtures from real bob 983b5134 via Scripts/generate-route-scope-fixtures.sh. athena swift build+test: 3328 pass (1 skipped) incl. 16 CaptureRouteScopeTests; Mac scratch bundle.sh + just typecheck-tests pass; Scripts/macos-ci-check run 48557980210: Lint+Build ok, all 7 CaptureRouteScopePanelTests + 16 CaptureRouteScopeTests pass, Test step red only on 5 pre-existing record tests identical to base master run 48551027544 (follow-up noted); docs-check green; epic-symbols empty.

## Dependencies

- **Depends on:** [bob-cli-we.3](bob-cli-we.3.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-we.6](bob-cli-we.6.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wm.4](../bob-cli-wm/bob-cli-wm.4.md) ◐ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-we.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.5/README.md) | [bob-cli-we.5](bob-cli-we.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@ccf7b47`](https://github.com/bobs-org/bob-mac-capture/commit/ccf7b47d5b089d0dcd8d3691353965c15fdc0955) | feat(capture): defer route scopes to Bob and present scoped menus | [bob-cli-we.5](bob-cli-we.5.md) | 2026-12-10 09:14:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-we.6][2] | Read full verification note of mac phase | 2 |
| read-by | [agent:research.8w.cdx][3] | Identify exact remaining predecessor work for a minimally blocked filter epic | 1 |
| read-by | [agent:research.8w.cld][4] | Check in-progress route-scope phase status to plan parallel @4-@7 epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.8w.cld/README.md

<!-- sase:referenced-by:end -->
