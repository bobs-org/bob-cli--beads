# Bead: bob-cli-vg.7.1.2 — Wire Change Parent into Bob Refs and verify it on macOS

[Bead Pages](../README.md) / [bob-cli-vg.7.1](bob-cli-vg.7.1.md) / bob-cli-vg.7.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.md) · **Assignee:** `bob-cli-vg.7.1.2` · **Size:** medium
**Created:** 2026-12-07 03:43:21 EST · **Closed:** 2026-12-07 10:34:59 EST
**Plan:** [202612/refs\_change\_parent.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_change_parent.md)

## Description

reparent-panel: integrate the card with the shared target cache, menu and keyboard routing, debounced previews, a serialized mutation lane, refresh and move-back; update docs and the already-authorized Ref Panel glossary, and verify macOS CI.

## Notes

[2026-12-07T13:35:20Z · bob-cli-vg.7.1.2] reparent-panel implemented. AppKit wiring: .changeParent menu item (Rename..Link to Today, capability-gated), Cmd-Shift-M chord + isMoveBack router, Change Parent card view with filter/rows/consequence strip, debounced (100ms) latest-wins preview worker, serialized mutation lane (reparentApply/moveBack, busy vs scan/rename), refresh+reselect, completion banner with single-shot Cmd-Z move-back (native undo preserved), Esc ladder dismiss, AppDelegate target-cache publication + config reset/reprobe, docs (refs.md Change Parent card, protocol.md command/field/compat row), glossary ref-panel updated + memory init. Evidence: portable swift test 3183 pass/0 fail (athena), Mac scratch bundle.sh + typecheck-tests green (fixed 1 real error: dup accessibility const), just docs-check green (refs 5999/protocol 5998/keyboard 5996 words, all under caps), Mac release timing p95 2.1ms@1k/4.6ms@4k targets (16ms budget). PENDING: snapshot macos-ci-check (staged monitor), host commit, exact-SHA ci.yml watch, then close.

[2026-12-07T14:08:26Z · bob-cli-vg.7.1.2--1] Fixed 14 RefsReparentPanelTests failures: support() cleared the shared target cache via updateRefsConfiguration and never re-published, so every preview waited on empty targets (reparentCalls stayed 0). support() now re-publishes cached targets after the capability probe; supportWithoutTargets covers the one missing-snapshot test. Re-running macos-ci-check.

[2026-12-07T14:27:03Z · bob-cli-vg.7.1.2--2] macos-ci-check retry failed on infra, not tests: run 47838556482 queued ~903s then reported no macOS steps and empty failed-job logs (snapshot e885575344f729dc823937a1548bec8c1ebb2f7f). Test-harness fix intact (support() re-publishes cachedTargets; supportWithoutTargets present). Re-running macos-ci-check unchanged. --message

[2026-12-07T14:59:06Z · bob-cli-vg.7.1.2--3] CI failure 47842675621 was a real footer-contract bug, not infra: testSuccessfulMoveOffersMoveBack got Optional("Moved back") vs Optional("Moved back under areas/alpha") at RefsReparentPanelTests.swift:535. Root cause: reparentFooterStatus preferred moveBackStatus(offer) even after completion, which is generic "Moved back" (offer.route is the pre-move-back route, so it cannot render the new destination). Fix: footer returns moveBackStatus(offer) only while offer.phase != .completed, otherwise reparentStatus (movedBackStatus(response), detailed). Failed-phase footer unchanged. Re-running macos-ci-check. --message

[2026-12-07T15:11:42Z · bob-cli-vg.7.1.2--4] macos-ci-check exit 2 is CI dispatch infra, not a code verdict: no matching push run found within 300s discovery for snapshot f3d4004275af97e71aeb6b8a302f4cd8ee6d932a on ci/precommit/c95a180ed3084d58f436e5b236a82003, zero macOS steps reported. Post-hoc gh shows run 47849263387 for that exact SHA/branch/event exists (queued, created 15:03:17Z) but was undiscovered before the deadline; branch was deleted by the script. Snapshot tree c10f9fd9d0c02306c0417374dccc53210b4978af equals master tree at 89511f58851c337fa9376b307f94aea8713deeb8 (fix intact: reparentFooterStatus gates moveBackStatus on offer.phase != .completed). Master push run 47849020065 for 89511f58 is in_progress and covers the same tree, so watching it to green instead of re-pushing an identical snapshot. Bead stays open; macOS Build/Test remain unverified.

[2026-12-07T15:34:43Z · bob-cli-vg.7.1.2--5] Master CI run 47849020065 SUCCESS on SHA 89511f58851c337fa9376b307f94aea8713deeb8 (https://github.com/bobs-org/bob-mac-capture/actions/runs/47849020065). Same tree as undiscovered snapshot f3d40042 (snapshot tree c10f9fd9 equals master tree). macOS 26 SwiftPM job 146732416763 success: Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall all green. Move-back footer fix (reparentFooterStatus detailed when offer.phase==completed) verified on exact-SHA master tree. -n

[2026-12-07T15:34:59Z · bob-cli-vg.7.1.2--5] Verified exact-SHA master CI run 47849020065 success on SHA 89511f58851c337fa9376b307f94aea8713deeb8 (https://github.com/bobs-org/bob-mac-capture/actions/runs/47849020065): macOS 26 SwiftPM Lint/Build/Test/Bundle/Verify/Launch/Install all green on tree containing move-back footer fix.

## Dependencies

- **Depends on:** [bob-cli-vg.7.1.1](bob-cli-vg.7.1.1.md) ✓ · ⧖ 2026-12-07

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.7.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.2.md) | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e4db0e7`](https://github.com/bobs-org/bob-cli/commit/e4db0e78a861d8cf8738d09aa707d6c515894140) | docs(glossary): mention Change Parent card in ref panel | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 2026-12-07 10:01:00 EST |
| bob-mac-capture | [`bob-mac-capture@89511f5`](https://github.com/bobs-org/bob-mac-capture/commit/89511f58851c337fa9376b307f94aea8713deeb8) | feat(mac-capture): wire Change Parent card and show detailed move-back footer | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 2026-12-07 10:02:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.6.1.land][1] | Check sibling notes | 2 |
| read-by | [agent:bob-cli-vg.7.1.2--3][2] | Diagnose testSuccessfulMoveOffersMoveBack failure to fix and re-run macos-ci-check | 1 |
| read-by | [agent:bob-cli-vg.7.1.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-vg.7.1.land--c][3] | Reread closed descendant before closing parent epic bob-cli-vg.7.1 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.land.md

<!-- sase:referenced-by:end -->
