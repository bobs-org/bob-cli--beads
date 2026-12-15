# Bead: bob-cli-61 — Stabilize RefsPanelModelTests refresh-reorder timeout on macOS CI

[Bead Pages](../README.md) / bob-cli-61

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5x.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5x.land.md) · **Size:** large
**Created:** 2026-10-09 14:42:09 EDT · **Closed:** 2026-10-23 17:17:05 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5x.4][1] | Triage outcome for the refresh timeout proposed in phase note #2 |
| related | [bead:bob-cli-67][2] | Same CI run 38010286522 on c4dc4b6; sibling Refs timing flake under degraded macOS runners |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5x/bob-cli-5x.4.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-67/README.md

<!-- sase:links:end -->

## Description

Proposing bead: bob-cli-5x.4 note #2. RefsPanelModelTests::testRefreshReordersFromNewDataKeepingSelection failed in macOS CI run 37962741576 (fec4293), and both attempts of 37971680341 (d808c6d), with model condition not met before the 5-second waitForModel deadline. The same test passed in 37968034913 (37b914c) and 37973573511 (8c10d52, 0.048 seconds); the test body is unchanged, and d808c6d..8c10d52 changes no Refs source or Refs fixture branch. These are cross-SHA observations, not a claimed same-SHA green rerun. Inspect whether late initial git-date publication can consume the manual-refresh rerank before its new snapshot starts. Compare testOpenRefreshesTodayWithoutRefreshingSnapshot, which waits for the git-added date before modifying its baseline. Confirm the root cause before applying a test-only settlement change or changing production refresh sequencing. Preserve selection and frozen-list behavior; do not just extend the timeout. This defect predates the scan service and UI, and active capture/ref-parent epics did not cause it.

---

\## Flake report

- **Test:** `RefsPanelModelTests::testRefreshReordersFromNewDataKeepingSelection`
- **Repro:** `swift test --filter RefsPanelModelTests.testRefreshReordersFromNewDataKeepingSelection (macOS 26; also observe full CI suite)`

Failed: 37962741576/fec4293 and 37971680341/d808c6d twice. Passed: 37968034913/37b914c and 37973573511/8c10d52. Test body unchanged; Refs source and fixture branch unchanged between last failing and passing SHA. No same-SHA green rerun or isolated serial reproduction established; full-suite scheduling is a suspected factor. Audited CI excerpts attached.

## Notes

[2026-10-10T04:22:26Z · bob-cli-66.land--6] LAND CORROBORATION (bob-cli-66): RefsPanelModelTests.testRefreshReordersFromNewDataKeepingSelection failed identically in both rerun attempts of bob-mac-capture CI run 38022607121 (commit 131e377, https://github.com/bobs-org/bob-mac-capture/actions/runs/38022607121): RefsPanelModelTests.swift:825 'model condition not met before timeout' after ~5.7s, the only failing case in the suite (34 tests, 1 failure). Prior turn verified the pre-rerun attempt on the same SHA passed this test (only failure there was the bob-cli-4k flake), so this is now same-SHA pass-then-fail-flake evidence, matching the late-git-date hypothesis. All 12 CaptureAgenda* suites plus CapturePanelEyeLineTests (incl. testCompactTopMatchesCenter, 3/3 passes) and CapturePanelModelTests were green in both reruns. Our branch f51cdc1..131e377 touches no Refs source, Refs fixture, or Refs test. Rerun budget for this run is exhausted (2/2 used); leaving the fix to this bead, no test edits made.

[2026-10-23T21:17:05Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): bob-mac-capture c81e00a fixed the root cause (pendingRefreshRerank is set only after pullAndWait) and the test wait. RefsPanelModelTests testRefreshReordersFromNewDataKeepingSelection passes in Mac CI 39998376587/40011724496 (green) and in the latest run 40022625780, whose only failures are the unrelated RefsLibraryTests now tracked as bob-cli-b7.

## +1 Evidence

> **+1** by `bob-cli-60.land` · 2026-10-09 17:19:54 EDT
> **Observed since:** 2026-10-09 17:16:23 EDT
>
> Corroboration from bob-cli-60.land; proposing evidence bob-cli-60.2 note #4/#5: macOS CI run 37990648063 attempt 1 on f949417 timed out only in RefsPanelModelTests.testRefreshReordersFromNewDataKeepingSelection (waitForModel 5s); rerun of the failed job on the identical f949417 SHA passed, including all lint/build/tests/bundle/install checks. Independently verified GH run metadata: final job 114026146710 succeeded at 2026-10-09T21:13:18Z. f949417 is test-only in CaptureCloseTaskCommaTests.swift; no Refs behavior changed between attempts. This is the existing refresh-order timeout, not epic bob-cli-60 work.

> **+1** by `bob-cli-66.land` · 2026-10-09 22:07:11 EDT
> **Observed since:** 2026-10-09 21:40:46 EDT
>
> Corroboration from bob-cli-66.land; proposing bead bob-cli-66.5 note #2. bob-mac-capture CI run 38010286522 on identical SHA c4dc4b6: attempt 2 failed RefsPanelModelTests.testRefreshReordersFromNewDataKeepingSelection at RefsPanelModelTests.swift:825 ('model condition not met before timeout', 5.102s); attempts 1 and 3 on the same SHA passed this test. c4dc4b6 is idle-agenda work (bob-cli-66) that changes no Refs source or Refs tests. Run: https://github.com/bobs-org/bob-mac-capture/actions/runs/38010286522

> **+1** by `11q.w0--1` · 2026-10-19 10:40:12 EDT
> **Observed since:** 2026-10-19 10:33:08 EDT
>
> Independent reproduction on bob-mac-capture b2f24d05042a551d441ebcb142aa4dc5d5d15b22, macOS 26 SwiftPM CI run 39268390857. RefsPanelModelTests.testRefreshReordersFromNewDataKeepingSelection failed at RefsPanelModelTests.swift:3625 "model condition not met before timeout" after 5.082s — the same refresh-reorder wait this bead tracks. The rest of RefsPanelModelTests passed (112 tests, 1 failure). Lint/Build green; Test compiled past emit-module. Out of scope for the HIGHLIGHTS unify plan. https://github.com/bobs-org/bob-mac-capture/actions/runs/39268390857

## References

- file:explicit:c6560e48933887da529d30d2

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-61: Stabilize RefsPanelModelTests refresh-reorder timeout on macOS CI [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-66.land--6][1] | confirm tracked-flake status for persistent RefsPanelModelTests.testRefreshReordersFromNewDataKeepingSelection CI failure on run 38022607121 | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander sweep: get the named test to verify in latest Mac CI | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-66.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
