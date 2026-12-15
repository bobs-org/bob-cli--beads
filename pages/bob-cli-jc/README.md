# Bead: bob-cli-jc — Poll fake-bob completion in the unchanged period-alias separator test

[Bead Pages](../README.md) / bob-cli-jc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-j9.land` · **Size:** small
**Created:** 2026-11-09 16:23:52 EST · **Closed:** 2026-11-17 11:06:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-jb][1] | Distinct fake-bob timing tests; keep separator completion polling separate from equals request-count cancellation |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jb/README.md

<!-- sase:links:end -->

## Description

In bob-mac-capture Tests/BobMacCaptureTests/CaptureSeparatorToggleTests.swift, testUnchangedAliasReplyLeavesPeriodLiteralWithoutOpeningPicker sleeps 200ms then reads FAKE_BOB_RECORD_PATH. The test file is unchanged since 90fa59d. Replace the sleep with a bounded wait for the observable capture-rewrite request and completion, keeping literal draft and no-picker assertions. Do not loosen production timeouts or modify alias behavior. Related bob-cli-jb concerns a distinct double-equals cancellation/request-count test.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureSeparatorToggleTests.swift::testUnchangedAliasReplyLeavesPeriodLiteralWithoutOpeningPicker`
- **Repro:** `swift test --filter CaptureSeparatorToggleTests.testUnchangedAliasReplyLeavesPeriodLiteralWithoutOpeningPicker`

Proposer bob-cli-j9.2 note #2 reported fail in run 42666675195 and pass on base 90fa59d/run 42657112529 and bd06c21/run 42666602607. Lander independently read failure at line 1118 in run 42666675195 (0.250s) and passes in 42686284282 (0.207s) and 42696688042 (0.313s); test file unchanged across these revisions. One observed failure among these three independently inspected runs; broad fail rate unknown and not reproduced serially. Exact whole-tree rerun parity was not established by this lander. Source root cause is reading the subprocess record after a fixed 200ms sleep.

## Notes

[2026-11-17T16:06:47Z · 1dh] Obsolete: bob-mac-capture 1e0a344e (2026-11-16 11:55Z) replaced both 200 ms sleeps with waitUntil { !model.rewriteInFlightForTesting }; last failure (run 43821665141) predates it. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-ji.7.1.land` · 2026-11-10 17:34:14 EST
> **Observed since:** 2026-11-10 17:13:35 EST
>
> Same root cause in the sibling test: CaptureSeparatorToggleTests.testOlderBobMoveAliasReplyLeavesLiteralWithoutOpeningPicker (line 1272) also sleeps 200ms before reading FAKE_BOB_RECORD_PATH. It failed (XCTAssertTrue on the capture-rewrite record) on bob-mac-capture master 1498f34, run 42912210207. That commit is docs-only on top of 62a7b70, whose run 42906549245 passed the test. Replace the fixed sleep with a bounded wait in both tests. Seen by the bob-cli-ji.7.1 land agent.

> **+1** by `bob-cli-jt.land` · 2026-11-10 19:13:24 EST
> **Observed since:** 2026-11-10 19:04:37 EST
>
> Triage of bob-cli-jt.2 note #5. Independently inspected run 42925346886 (8028dbfe): CaptureSeparatorToggleTests.testOlderBobMoveAliasReplyLeavesLiteralWithoutOpeningPicker fails at line 1272 after 0.237s while testing whether the rewrite argv reached the record. The phase reported it also fails in 42916862918 and passes in 42887591461 and 42921174259. Current source still sleeps 200ms; this matches the sibling fixed-sleep race already corroborated here.
>
> **References:** file:explicit:5d919abc2555b8f911456244

> **+1** by `bob-cli-kj.land` · 2026-11-11 19:24:19 EST
> **Observed since:** 2026-11-11 18:44:23 EST
>
> Corroborated via bob-cli-kj.5 (PROPOSED FOLLOW-UP, triaged by bob-cli-kj.land): CaptureSeparatorToggleTests.testUnchangedAliasReplyLeavesPeriodLiteralWithoutOpeningPicker failed on exact-SHA macOS run 43112612175 (bob-mac-capture 1e83c03) and passed (0.212 s) on fully green run 43117124821 (7fceb52); the test file was unchanged between them.

## References

- file:explicit:1d6d71ab0242c32754b782ca
- file:explicit:5d919abc2555b8f911456244

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jc: Poll fake-bob completion in the unchanged period-alias separator test [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-j9.land--2][1] | Confirm phase/task status, descendants, and notes for bob-cli-j9 closeout | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--1][2] | Compare the failed check diagnostics with previously recorded CI failures | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--5][2] | Review recorded known verification failure scope for approved closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-j9.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ji.7.1.land.md

<!-- sase:referenced-by:end -->
