# Bead: bob-cli-b7 — bob-mac-capture macOS CI: three RefsLibraryTests scan tests fail after the scan-receipt observer landed

[Bead Pages](../README.md) / bob-cli-b7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md) · **Size:** medium
**Created:** 2026-10-23 17:10:13 EDT · **Closed:** 2026-10-24 09:28:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-at][1] | bob-cli-at.6 scan-receipt observer (6dc2c12) preceded the failures |
| related | [bead:bob-cli-be][2] | Remaining macOS CI reds after b7's RefsLibraryTests fix on 6d41b2e |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-at/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-be/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `BobMacCaptureTests.RefsLibraryTests/testScanRunsOneScanArgv (+ testSecondScanMidFlightReturnsFalse, testFinishedAfterPostScanListWithNewRows)`

bob-mac-capture macOS CI fails on two consecutive SHAs, 1c35b30 (run 40022204228) and
6e1f84c (run 40022625780). On both, all 2922 tests run and the same three fail:

\```
RefsLibraryTests.swift:614 testFinishedAfterPostScanListWithNewRows: expected scan and post-scan list in record
RefsLibraryTests.swift:543 testScanRunsOneScanArgv: XCTAssertEqual failed: ("0") is not equal to ("1")
RefsLibraryTests.swift:573 testSecondScanMidFlightReturnsFalse: XCTAssertEqual failed: ("0") is not equal to ("1")
\```

The last green run is 9fb67f3 (40011724496: 2908 tests, 0 failures). 6dc2c12 "feat(refs):
observe scan receipts and notify for open PDF updates" (bob-cli-at.6) first failed to compile
(40015370455, RefsScanReceiptObserver.swift); 1c35b30 and 6e1f84c fixed compilation. The scan
path now records no `ref scan` argv in the fake-bob record, so the scan receipt observer
change plausibly altered how RefsLibrary invokes or records the scan. That is a lead, not a
verified root cause. Same failures on two SHAs, so this is not a flake. Run 40022204228 also
had one `RefsRankingTests.testPerformanceGuard` overrun (10.13 s vs 10.0 s), which did not
recur on 6e1f84c; treat that one as a separate possible flake.

## Notes

[2026-10-24T13:28:51Z · bob-cli-an.6.6.6.5.land] Verified by lander bob-cli-an.6.6.6.5 (2026-10-24). bob-mac-capture 6d41b2e updates RefsLibraryTests to the attended scan argv 'ref scan -a -w -f json' that the scan-receipt observer work introduced. Root cause: the expectation was stale; the scan was never missing. macOS CI run 40095658827 on 6d41b2e executes 2938 tests; testScanRunsOneScanArgv, testSecondScanMidFlightReturnsFalse, and testFinishedAfterPostScanListWithNewRows are no longer among the failures (they failed on 54131b1 run 40090432753). The run's only failures are three CapturePanelModelTests submit-argv assertions that also failed on 54131b1 and predate this fix. They had no owner, so the lander filed them as bob-cli-be (ci, linked related to b7). Assertions were tightened to the real argv, not weakened.

## +1 Evidence

> **+1** by `bob-cli-an.6.6.6.land` · 2026-10-24 06:41:24 EDT
> **Observed since:** 2026-10-24 06:30:01 EDT
>
> bob-cli-an.6.6.6 land audit: GitHub Actions run 40084777082 on bob-mac-capture 22598dc executes 2931 tests and fails only the same three RefsLibraryTests scan nodes (lines 614, 543, 573). Run 40086037387 on 8400bd3 repeats those three alongside 21 new assertions caused by this epic capture capability change, which remain on bob-cli-an.6.6.6. Proposing source is the land audit, not a child PROPOSED FOLLOW-UP. No causal active epic found: the scan observer belongs to closed bob-cli-at; current active plans own other features. Reuse this task; no duplicate.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-b7: bob-mac-capture macOS CI: three RefsLibraryTests scan tests fail after the scan-receipt observer landed [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.5--2][1] | Verify bob-cli-b7 and its parent chain remain open after closing only the phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.land][2] | Lander of bob-cli-an.6.6.6.5 rechecking evidence before closing this task | 2 |
| read-by | [agent:bob-cli-an.6.6.land][3] | Lander bob-cli-an.6.6: rank candidates for the batch-4 successor epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md

<!-- sase:referenced-by:end -->
