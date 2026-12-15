# Bead: bob-cli-67 — RefsLibrary follow-up coalescing test sometimes records an extra ref list call on macOS CI

[Bead Pages](../README.md) / bob-cli-67

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-66.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-66.land.md) · **Size:** large
**Created:** 2026-10-09 22:07:31 EDT · **Closed:** 2026-10-26 12:44:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-4k][1] | Same CI run 38010286522 on c4dc4b6; sibling fakeBob timing flake |
| related | [bead:bob-cli-61][2] | Same CI run 38010286522 on c4dc4b6; sibling Refs timing flake under degraded macOS runners |
| related | [bead:bob-cli-c0][3] | Sibling intermittent Refs model refresh-sequencing flake on macOS CI (extra ref list call); may share refresh/follow-up timing causes |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4k/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-61/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-c0/README.md

<!-- sase:links:end -->

## Description

Proposing bead: bob-cli-66.5 note #2 (epic bob-cli-66). Investigate the intermittent extra `ref list` call in `RefsLibraryTests.testTriggersDuringRefreshRunExactlyOneFollowUp` (`Tests/BobMacCaptureTests/RefsLibraryTests.swift:189-212`) on macOS CI. Root cause not established. Related flakes in the same CI run are already tracked as bob-cli-4k (StartPending preview timeout) and bob-cli-61 (RefsPanelModelTests refresh-reorder timeout).

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/RefsLibraryTests.swift::testTriggersDuringRefreshRunExactlyOneFollowUp`
- **Repro:** `swift test --filter RefsLibraryTests.testTriggersDuringRefreshRunExactlyOneFollowUp (macOS 26; also observe the full CI suite)`

bob-mac-capture CI run 38010286522 ran three attempts on the identical SHA c4dc4b6 (idle-agenda work for bob-cli-66, which changes no Refs source or Refs tests). Attempt 1 failed `RefsLibraryTests.testTriggersDuringRefreshRunExactlyOneFollowUp` at `Tests/BobMacCaptureTests/RefsLibraryTests.swift:211` with `XCTAssertEqual failed: ("5") is not equal to ("4")` after 7.088s: the record had one more `argv=ref list` call than the three-trigger, one-follow-up expectation. Attempts 2 and 3 on the same SHA passed this test (they failed different, already-tracked timing tests: bob-cli-4k and bob-cli-61). Observed fail rate: 1 in 3 same-SHA attempts, under GitHub's degraded macOS arm64 capacity annotation. Serial or isolated reproduction was not tried (no macOS toolchain on athena). The test's comment says the follow-up pass reuses just-backfilled git dates and skips its git `ref list -g` pass. A plausible but unconfirmed cause is the follow-up starting before the git-date backfill publishes under load, so it runs an extra git pass. Confirm the root cause before changing the test's expectation or the RefsLibrary follow-up sequencing; do not just widen timeouts. Proposed by bob-cli-66.5 note #2 and triaged by bob-cli-66.land. Run: https://github.com/bobs-org/bob-mac-capture/actions/runs/38010286522

## Notes

[2026-10-26T16:44:08Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land] Resolved by bob-mac-capture eed300d (2026-10-11), verified by batch-13 phase refs-refresh-flake (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.4). Cause: the queued plain follow-up snapshotted the still-empty git-date cache, suspended in checkFilesAndSweep, and then published that stale snapshot over the git pass's merge, triggering a 5th ref list -g call. runSnapshotPass now copies gitAddedDates/gitAddedAt from the live snapshot after the sweep await, just before publishing (RefsLibrary.swift:763-778 on master d8a828f). Lander checked that the flake SHA c4dc4b6 (2026-10-09) predates eed300d and that eed300d is an ancestor of origin/master. The test's expectation (4 ref list, 3 plan) and timeouts are unchanged. Regression tests testSnapshotPassKeepsGitDatesMergedDuringItsSweep and testRefreshCarriesGitAddedAtAndSkipsASecondGitPass remain. CI run 40334595958 job 121612668782 at 7b9bbdd: all 38 RefsLibraryTests passed, including this test (6.58 s). The job's 18 failures are outside RefsLibrary.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-67: RefsLibrary follow-up coalescing test sometimes records an extra ref list call on macOS CI [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][1] | Need the original flake report SHA and date | 3 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][2] | Check whether the hidden-library refresh flake is already tracked | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
