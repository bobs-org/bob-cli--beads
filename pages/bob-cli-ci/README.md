# Bead: bob-cli-ci — bob-mac-capture macOS CI: six RefsPanel Highlights-key/tab-restore XCTests fail on every master run since 1311536

[Bead Pages](../README.md) / bob-cli-ci

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md) · **Size:** large
**Created:** 2026-10-26 12:48:21 EDT · **Closed:** 2026-10-26 15:32:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8j][1] | Earlier, different RefsPanel/Refs* macOS CI failure set in the same suites |
| related | [bead:bob-cli-cc][2] | Active epic cc's Mac phases (cc.7-cc.9) touch the same RefsPanelModel Highlights paths; cc.7's new Copy test also fails |
| related | [bead:bob-cli-cr][3] | ci fixed the other RefsPanel Highlights-key tests; cr is the remaining red RefsPanel test on master |
| related | [bead:bob-cli-d4][4] | Same test node, but ci repaired deterministic currentID/snapshot value bugs; d4 records an exact-SHA intermittent model-condition timeout with unknown synchronization root cause |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8j/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cc/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cr/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-d4/README.md

<!-- sase:links:end -->

## Description

\## CI failure

bob-mac-capture's macOS CI Test step has failed on every master run since 1311536 "feat(refs): ephemeral Highlights-key session on focused page" (agent 14b, 2026-10-25 15:24 EDT, no epic). The last green run was 40195734261 at 461f46c. The same six RefsPanel tests fail in runs 40225855522 (1311536), 40334595958 (7b9bbdd), 40354939648 (672ee8a), and 40358201800 (d8a828f), except testHighlightsKeySelectsCurrentTab, which passed in the d8a828f run. Assertions at d8a828f (run 40358201800):

- RefsPanelDesignTests.testRefsPanelStatesToPNG: RefsPanelDesignTests.swift:1901 "ref/chat/today_report.md" != "ref/chat/morning_notes.md"; :2080 XCTAssertNotEqual both "ref/chat/today_report.md".
- RefsPanelModelTests.testHighlightsTabsShowResetsAndLibraryRestoresTheFilter: :3060 XCTAssertTrue; :3065 nil != 90.0; :3086 nil != "ref/chat/small_reading.md"; :3087 nil != 90.0.
- RefsPanelModelTests.testHighlightsKeyFocusPublishesAndReveals: :3151 XCTUnwrap RefsInspectorFocus nil; :5651 model condition timeout.
- RefsPanelModelTests.testHighlightsKeyFocusReselectionRearmsAndCtrlDCancels: :3238 XCTAssertNotNil; :5651 timeout.
- RefsPanelModelTests.testTabSwitchUsesTheSwitcherPreselectionOnceOnTheNextShow: :4004 "ref/blogs/small_opened.md" != "ref/books/small_book.md"; :4005/:4012 "ref/chat/small_reading.md" != "ref/blogs/small_opened.md"; :5651 timeout.
- RefsPanelModelTests.testHighlightsKeySelectsCurrentTab: failed at 1311536, 7b9bbdd, and 672ee8a.

The pattern is selection and restore state (the restored selection, a 90.0 scroll offset, the inspector focus), which the Highlights-key session in 1311536 now changes on focus. Decide per test whether the product regressed or the expectation predates the intended Highlights-key behavior. Do not weaken assertions without that evidence. Closed bob-cli-8j and bob-cli-ag covered earlier, different failures of some of these suites.

Not included: RefsPanelModelTests.testHighlightsCopyShowStashesAndLibraryRestoresTheFilter has failed since it was added by cc.7 (7b9bbdd). It is recorded as a DISCOVERED ISSUE on active epic bob-cli-cc.

Found by the batch-13 lander (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land) during the backlog audit. Phase refs-refresh-flake (.4) first saw the red job at 7b9bbdd ("18 failures outside RefsLibraryTests").

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/RefsPanelModelTests.swift::testHighlightsTabsShowResetsAndLibraryRestoresTheFilter (+5: RefsPanelDesignTests.testRefsPanelStatesToPNG, testHighlightsKeyFocusPublishesAndReveals, testHighlightsKeyFocusReselectionRearmsAndCtrlDCancels, testTabSwitchUsesTheSwitcherPreselectionOnceOnTheNextShow, testHighlightsKeySelectsCurrentTab)`

The same assertions fail in all four master runs from 1311536 through d8a828f (40225855522, 40334595958, 40354939648, 40358201800); the run before 1311536 (461f46c) was green; failures are value mismatches, not only timeouts.

## Notes

[2026-10-26T19:32:46Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land] Resolved by batch-14 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.2 (bob-mac-capture bdeb4aa) plus lander fix d05f5a5. Per-test classification: Design PNG and Tabs-restore tests had outdated/invalid fixtures (fixed without weakening assertions); Highlights-key focus publish/reselection exposed a stale willSet content read (fixed to use the emitted snapshot); CurrentTab exposed libraryDidPublish dropping RefsTabsListing.currentID (preserved); TabSwitch split into persistent-Tabs and ephemeral-session cases. CI on bdeb4aa showed phase .2's new testHighlightsKeyFocusUsesContentCachedBeforeTheTabsSnapshot delivering the focus twice: selectedID didSet armed and fired, then the snapshot handler re-armed and fired again. The lander removed the redundant re-arm (d05f5a5; portable-check 1672 pass; mac scratch bundle + typecheck-tests PASS, scratch cleaned). macOS CI run 40383389151 on d05f5a5: testRefsPanelStatesToPNG, testHighlightsTabsShowResetsAndLibraryRestoresTheFilter, testHighlightsKeyFocusPublishesAndReveals, testHighlightsKeyFocusReselectionRearmsAndCtrlDCancels, testHighlightsKeySelectsCurrentTab, testTabSwitchUsesTheSwitcherPreselectionOnceInPersistentTabs, testHighlightsSessionSwitchRestoresTheLibraryViewWithTabsOff, and testHighlightsKeyFocusUsesContentCachedBeforeTheTabsSnapshot all passed. Master run 40384861340 (591e4fe, after cc's Copy-fixture fix) has one remaining failure, testQueuedCodeKeyCopiesWhenCatalogReturns from cc.9 c7a5f37, outside this task's scope; filed as bob-cli-cr.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ci: bob-mac-capture macOS CI: six RefsPanel Highlights-key/tab-restore XCTests fail on every master run since 1311536 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.2--4][1] | Verify the parent RefsPanel CI task remains open after phase closure | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land][2] | Need target task scope and status for landing closeout | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
