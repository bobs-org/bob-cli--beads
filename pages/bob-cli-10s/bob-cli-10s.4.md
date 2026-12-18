# Bead: bob-cli-10s.4 — Build link-hints keycap overlay, multi-transport dispatcher, Settings toggle, and AppDelegate wiring

[Bead Pages](../README.md) / [bob-cli-10s](README.md) / bob-cli-10s.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9o.plan.md) · **Assignee:** `bob-cli-10s.4` · **Size:** medium
**Created:** 2026-12-18 07:58:17 EST · **Closed:** 2026-12-18 15:17:17 EST
**Plan:** [202612/highlights\_link\_hints.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md)

## Description

overlay-dispatch: build HighlightsLinkHintsPanel (Accessibility first responder, dark semantic keycap badges, target washes, Liquid Glass mode capsule, local key + global mouse/scroll monitors), HighlightsLinkHintsDispatcher (foreground, GoTo, Chrome osascript argv, burst glass toasts), Settings toggle, AppDelegate wiring, and tests/render fixtures.

## Notes

[2026-12-18T17:57:24Z · bob-cli-10s.4] PROPOSED FOLLOW-UP: Chrome 159 still activates on the specified osascript F transport (make new tab with URL + restore active tab index returns OK:<id> but steals focus). Phase 4 implemented the locked preserve_tab argv script anyway; do not treat OK:<id> as proof of nonactivation. Research contingency is MV3 native messaging with chrome.tabs.create({windowId, url, active:false}). Do not implement MV3 in this epic unless Bryan reopens the transport decision.

[2026-12-18T18:21:52Z · bob-cli-10s.4--1] macos-ci-check run 50355473053 (snapshot 9475a8f6) sat queued 15m on macos-26, then GitHub cancelled the job with 0 steps and empty logs. Workflow conclusion was failure; not a lint/build/test verdict. Overlay-dispatch files were in the snapshot. Retrying now that master CI is idle.

[2026-12-18T19:16:12Z · bob-cli-10s.4--2] macos-ci-check run 50359930200 (snapshot dc09aff9) failed Test: HighlightsLinkHintsPanelTests.testPanelKeyHandlingNarrowsPrefixFlipsModeAndDismisses expected prefixMatched on S, but the 3-hint fixture assigns one-letter S/A/D so unique complete S dispatches web. Fixture now uses the 15-hint codebook (SS/SA prefix); added unique one-letter dispatch coverage. Mac scratch bundle.sh + typecheck-tests PASS after the fix. Retrying macos-ci-check.

[2026-12-18T20:17:17Z · bob-cli-10s.4--3] macos-ci-check green on exact SHA; portable-check 3562 tests; Mac scratch bundle.sh + typecheck-tests PASS for overlay-dispatch.

## Dependencies

- **Depends on:** [bob-cli-10s.1](bob-cli-10s.1.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [bob-cli-10s.2](bob-cli-10s.2.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [bob-cli-10s.3](bob-cli-10s.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [bob-cli-10s.5](bob-cli-10s.5.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10s.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.4.md) | [bob-cli-10s.4](bob-cli-10s.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@2551fef`](https://github.com/bobs-org/bob-mac-capture/commit/2551fef0798e7239d04b31d56177cfa7e3533b37) | feat(refs): add Highlights link-hints overlay, dispatcher, and Settings toggle | [bob-cli-10s.4](bob-cli-10s.4.md) | 2026-12-18 15:18:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10s.4--3][1] | Confirm phase status, notes, and parent before close | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.4.md

<!-- sase:referenced-by:end -->
