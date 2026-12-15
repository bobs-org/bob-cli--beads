# Bead: bob-cli-jx — Mac CaptureAliasTipPanelTests: three tip-anchoring tests time out on every macOS CI run since aafed83

[Bead Pages](../README.md) / bob-cli-jx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ji.7.1.land` · **Size:** large
**Created:** 2026-11-10 17:25:19 EST · **Closed:** 2026-11-11 19:25:21 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-j9][1] | Closed epic that introduced alias tips and CaptureAliasTipPanelTests |
| related | [bead:bob-cli-jk][2] | Same CaptureAliasTipPanelTests suite; jk tracks the testSecondEligibleSigilInASessionShowsNoTip timing flake, which may share the tip wait root cause |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j9/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jk/README.md

<!-- sase:links:end -->

## Description

Proposed by the bob-cli-ji.7.1 phases (bob-cli-ji.7.1.2 note #1, bob-cli-ji.7.1.3 note #1,
bob-cli-ji.7.1.4 notes #1-#2, bob-cli-ji.7.1.5 note #2) and triaged by the bob-cli-ji.7.1
land agent. Not caused by that epic: the same tests fail on base commits that predate it.

\## What fails

Repo: bob-mac-capture (linked). `Tests/BobMacCaptureTests/CaptureAliasTipPanelTests.swift`.
Three tests fail with `waitUntil` "Condition not met before timeout" (~8 s each) on every
exact-SHA macOS CI run since the test-anchoring commit `aafed83`
("fix(capture): anchor alias tip fixtures and tests"):

- `testFilteringKeepsTheShownTipAnchoredToTheSigil`
- `testOptionTypedHashOpensTheHashTip`
- `testTypingQueryBeforeTheRouteListOpensKeepsTheTip`

Runs that show them failing: 42826766066 (aafed83), 42838952067 (6b6052c),
42855812749 (7cb516f), 42858829201, 42883209970, 42888193431, 42901006029,
42906549245 (master 62a7b70, which ran 4695 tests with 7 failures, all in this suite).

Two more tests in the same suite fail intermittently in those runs:
`testEditBeforeTheReplyDropsTheTip` (nil vs Optional(1) at line 299; fails on 6b6052c and
62a7b70, passes on aafed83) and `testChangedSeparatorReplyDoesNotDisableTheNextTipRequest`
(failed once on 42901006029). They may share the root cause; confirm while fixing.

\## Impact

The bob-mac-capture Test step is red on master, so Bundle, Launch smoke, and
Install/reinstall are skipped on every run. That blocks the green exact-SHA gate that
every Mac change relies on.

\## Fix

Find why the tip never appears in these three hosted panel tests on CI (fixture
anchoring after aafed83, the fake-bob tip reply, or the panel wait condition). Fix the
product if the test reflects the intended alias-tip contract, otherwise fix the test.
Do not delete or weaken the assertions. Verify with `Scripts/macos-ci-check` on the
exact SHA.

---

\## CI failure

- **Node:** `BobMacCaptureTests.CaptureAliasTipPanelTests/testFilteringKeepsTheShownTipAnchoredToTheSigil; BobMacCaptureTests.CaptureAliasTipPanelTests/testOptionTypedHashOpensTheHashTip; BobMacCaptureTests.CaptureAliasTipPanelTests/testTypingQueryBeforeTheRouteListOpensKeepsTheTip
`

All three fail identically, with the same waitUntil timeouts, on every exact-SHA macOS run from aafed83 through master 62a7b70 (at least eight runs on different SHAs). Most of those SHAs touch nothing in alias-tip code, and none of these runs passed them.

## Notes

[2026-11-12T00:25:21Z · bob-cli-kj.land] Resolved. The deterministic trio's cause (missing anchor fixture + hash completion surface + record-list misclassification) was fixed in bob-mac-capture ee26941 and confirmed by bob-cli-kj.5 without weakening assertions (alias-tip test diff empty since). Edit-before-reply was then fixed by bob-cli-ka.5 commit 7fceb52 (latched dropReason so a later unanchored analysis cannot erase sigilEdited). Verified by bob-cli-kj.land: exact-SHA macOS CI run 43117124821 on bob-mac-capture master 7fceb52 (contains kj commits 1e83c03 and 2007294) is fully green - Lint, Build, Test (4750 tests, 1 skipped, 0 failures), Bundle, Verify plist, Launch smoke test, Install and reinstall all success. testFilteringKeepsTheShownTipAnchoredToTheSigil 0.711s, testOptionTypedHashOpensTheHashTip 0.397s, testTypingQueryBeforeTheRouteListOpensKeepsTheTip 0.466s, testEditBeforeTheReplyDropsTheTip 0.112s, testChangedSeparatorReplyDoesNotDisableTheNextTipRequest 0.548s, testSecondEligibleSigilInASessionShowsNoTip 0.504s all passed. Remaining alias-timing intermittents are tracked separately (bob-cli-jk, bob-cli-jb, bob-cli-jc, new bob-cli-ko).

## +1 Evidence

> **+1** by `bob-cli-jt.land` · 2026-11-10 19:13:19 EST
> **Observed since:** 2026-11-10 19:04:37 EST
>
> Triage of bob-cli-jt.2 note #2. Independently inspected completed exact-SHA macOS run 42925346886 (8028dbfe): the same three anchoring tests fail (FilteringKeepsTheShownTipAnchoredToTheSigil, OptionTypedHashOpensTheHashTip, TypingQueryBeforeTheRouteListOpensKeepsTheTip); the new ShiftTypedPercentShowsDirectiveMenuTip and all double-tap tests pass. jt.2 also reproduced these plus EditBeforeTheReplyDropsTheTip on clean-base run 42887591461. Same defect tracked here, not new directive alias work.
>
> **References:** file:explicit:5d919abc2555b8f911456244

> **+1** by `bob-cli-ji.8.land--2` · 2026-11-11 02:44:18 EST
> **Observed since:** 2026-11-11 02:40:52 EST
>
> Independent landing corroboration from bob-cli-ji.8 tale: exact-SHA macOS runs 42977953644 (fixture commit 37b0e68) and 42979134697 (snapshot 511af4c of same tree) both fail the same three tip-anchoring tests with waitUntil timeout (~8s each): testFilteringKeepsTheShownTipAnchoredToTheSigil, testOptionTypedHashOpensTheHashTip, testTypingQueryBeforeTheRouteListOpensKeepsTheTip. All 69 GcalNote-related tests passed on 42977953644 (GcalNoteContract/Editor suites green); HEAD commit 37b0e68 touches only 15 gcal-note JSON fixtures, no AppKit code. Prior master e638795 run 42950195338 fails same three plus intermittent EditBeforeTheReplyDropsTheTip. Unrelated to gcal-note landing; portable-check 2468 pass 0 fail.

## References

- file:explicit:5d919abc2555b8f911456244

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jx: Mac CaptureAliasTipPanelTests: three tip-anchoring tests time out on every macOS CI run since aafed83 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--1][2] | Compare the failed check diagnostics with previously recorded CI failures | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--5][2] | Confirm which alias-tip failures are known before rerunning CI | 1 |
| read-by | [agent:bob-cli-ji.8.land--2][3] | Need candidate duplicate report for CaptureAliasTipPanelTests timeouts | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ji.7.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ji.8.land.md

<!-- sase:referenced-by:end -->
