# Bead: bob-cli-fu — bob-mac-capture macOS CI: 14 hosted XCTests beyond bob-cli-f3 fail on 2884ea2 (clip preview, command accept submit, real keep-moving pull-in order)

[Bead Pages](../README.md) / bob-cli-fu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fn.land` · **Size:** large
**Created:** 2026-11-02 07:02:17 EST · **Closed:** 2026-11-05 19:56:01 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-f3][1] | Same master Test step; f3 owns the other seven failing hosted tests in run 41435470545 |
| related | [bead:bob-cli-ge][2] | The current CI failure bead includes the clip and submit tests whose grammar-5 gate exposed this broader fixture drift. |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f3/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ge/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked). Master macOS CI run 41435470545 on 2884ea2 ("fix(build): restore the BobMacCapture build and test type-check") is the first master run in a while whose Build step passes. Hosted XCTests therefore ran again, and the Test step fails 21 tests. Seven are already tracked by bob-cli-f3 (line-case undo, three `+` separator toggle tests, two task-type hosted tests, task-type retype). This task covers the other 14, which no bead tracks:

- 11 × `BobMacCaptureTests.CaptureClipPreviewHostedTests` (activation refresh/polling, clipboard counter re-preview, polling teardown/retention, `%c` draft reads the clipboard, counted clip history, focus loss/hide invalidation, ≤1 Hz polling, polling stop on hide/focus loss/draft removal). Most are `XCTAssertTrue failed` or `Condition not met before timeout` at CaptureClipPreviewHostedTests.swift:27-360. Suite origin: a8e2ab6 (read clips in live preview).
- `CapturePanelModelTests.testCommandAcceptInsertsAndSubmits` (line 1570-1572) and `testBlockIDLinkCommandAcceptSubmits` (1872-1874): the insert happens but submission never fires, so the draft stays `^sase:deep-fix` / `@file:ready` instead of `""`.
- `CapturePullInChoiceModelTests.testRealKeepMovingFixtureOpensChoiceAndSubmitsItsOpaqueKey` (lines 79-80): offer order `[^p, ^b, ^a]` vs expected, and the submitted key is `^p` vs `^a`. Suite origin: 90bd9ba (bob-cli-fb.5, block presentation and pull-in choices).

Not caused by bob-cli-fn: all 13 `CaptureListPanelTests` from bob-cli-fn.4 (0f2f46f) pass in the same run. fn.4 changed only project-task block-ID accepts (`blockIDSplice`) and the list-header newline, not active-task command accept, clip preview, or pull-in choice. Build was red on master from roughly bob-cli-fb.5 until 2884ea2, so these hosted tests have not executed on master for many commits. Bisect across that window instead of assuming one culprit.

Evidence: `gh run view 41435470545 -R bobs-org/bob-mac-capture --log-failed`.

Done when a master push (or a `Scripts/macos-ci-check` precommit snapshot) runs these 14 tests green with no assertion weakened. Fix the product when the test reflects the intended contract; update the test only when a later accepted contract deliberately changed the behavior, and cite that change.

---

\## CI failure

- **Node:** `BobMacCaptureTests.CaptureClipPreviewHostedTests (11), CapturePanelModelTests.testCommandAcceptInsertsAndSubmits, CapturePanelModelTests.testBlockIDLinkCommandAcceptSubmits, CapturePullInChoiceModelTests.testRealKeepMovingFixtureOpensChoiceAndSubmitsItsOpaqueKey`

Observed on one run only (41435470545), but every failure reports a specific wrong value, not a crash or infrastructure error: drafts left unsubmitted, the offer order p,b,a, and clip-preview assertion mismatches. These hosted tests had not executed on master for many commits because Build was red. Rerun once to confirm before fixing.

## Notes

[2026-11-06T00:56:01Z · bob-cli-h8.land] All named tests pass on bob-mac-capture master run 42123822997 on 3ba25d65 (2026-11-05), checked by the bob-cli-h8 land agent: all 17 CaptureClipPreviewHostedTests cases, CapturePanelModelTests.testCommandAcceptInsertsAndSubmits and testBlockIDLinkCommandAcceptSubmits, and CapturePullInChoiceModelTests.testRealKeepMovingFixtureOpensChoiceAndSubmitsItsOpaqueKey.

## +1 Evidence

> **+1** by `bob-cli-fe.land` · 2026-11-02 14:03:44 EST
> **Observed since:** 2026-11-02 13:32:26 EST
>
> Independent repro from the bob-cli-fe land agent: bob-mac-capture master macOS CI run 41479052164 on a58e4f0 (Build passes, Test fails 21 XCTests, 43 failure records). The same 14 nodes fail: 11 CaptureClipPreviewHostedTests (XCTAssertTrue failed / Condition not met before timeout at CaptureClipPreviewHostedTests.swift:108-209), CapturePanelModelTests.testCommandAcceptInsertsAndSubmits and testBlockIDLinkCommandAcceptSubmits, and CapturePullInChoiceModelTests.testRealKeepMovingFixtureOpensChoiceAndSubmitsItsOpaqueKey. All 10 tests that bob-cli-fe.9 (72daffb, split/merge previews) added pass in that run, so the merged-Pomodoro epic did not cause these. Evidence: gh run view 41479052164 -R bobs-org/bob-mac-capture --log-failed

> **+1** by `17m--1` · 2026-11-03 15:33:57 EST
> **Observed since:** 2026-11-03 15:23:50 EST
>
> Independent reproduction in macOS 26 SwiftPM run 41709503302 on SHA 788806a7a20989cd0aa20584ad413ef0b2852789: the same 11 CaptureClipPreviewHostedTests, two command-accept submit tests, and real keep-moving opaque-key test failed. The run also failed KeepMovingChoiceHasDistinctContextAndRanksLast (project classified where keep_moving was expected). Build and the TODAY badge tests passed.
>
> **References:** file:explicit:b8de9d2e1ad7e25ea841ac15

## References

- file:explicit:b8de9d2e1ad7e25ea841ac15

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fu: bob-mac-capture macOS CI: 14 hosted XCTests beyond bob-cli-f3 fail on 2884ea2 (clip preview, command accept submit, real keep-moving pull-in order) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:17m--1][1] | Need to check whether the current macOS CI failures duplicate this existing report | 1 |
| read-by | [agent:bob-cli-fe.land][2] | Need the candidate report for Mac CI test failures | 2 |
| read-by | [agent:bob-cli-h4.4--5][3] | Check whether the repeated separator-alias and editor-motion CI failures overlap this existing Mac CI report | 1 |
| read-by | [agent:bob-cli-h8.land][4] | Verify mac bead closes | 3 |
| read-by | [agent:bob-cli-he.land][5] | Need the candidate report for bob-mac-capture macOS CI hang and failing XCTests | 1 |
| read-by | [agent:research.3b.cdx][6] | Compare active epic scope with high-impact correctness and CI task candidates | 1 |
| read-by | [agent:research.3b.grk][7] | Rank high-impact ready task beads and check overlap with live epics | 1 |
| read-by | [agent:research.3b.mus][8] | research top beads needs mac build, ledger, and alert bead details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.17m.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h4.4.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-he.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
