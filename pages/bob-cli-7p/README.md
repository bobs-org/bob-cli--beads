# Bead: bob-cli-7p — RefsPanelModelTests queued-digit copy test fails and crashes xctest (Index out of range) on macOS CI since 24e4bc5

[Bead Pages](../README.md) / bob-cli-7p

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-7n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7n.land.md) · **Size:** large
**Created:** 2026-10-14 15:20:11 EDT · **Closed:** 2026-10-23 17:17:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8e][1] | Same CI runs fail both this bead's template tests and 7p's RefsPanelModel copy crash; fixes may collide in shared test fixtures |
| related | [bead:bob-cli-8j][2] | Other tracked Refs/template XCTest failures in the same red macOS CI baseline |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8e/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8j/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked). Since the bob-cli-7k land commit 24e4bc5 ("fix(refs): repair copy card landing behavior"), macOS CI fails `RefsPanelModelTests.testQueuedDigitCopiesWhenTheShowLoaderReturns`. Right after that test, the test process crashes with `Swift/ContiguousArrayBuffer.swift:692: Fatal error: Index out of range`, and xctest exits with `unexpected signal code 5`.

Failing assertions (identical in runs 38609278084 at 24e4bc5, 38610865626 at 734a5b0, and 38617607253 at f2a5cb5):
- `RefsPanelModelTests.swift:122` XCTAssertTrue failed
- `:127` ("nil") is not equal to ("Optional(RefsCore.RefsCopyNotesState.loading)")
- `:129` ("nil") is not equal to ("Optional(RefsCore.RefsCopyKey.note(1))")
- `:130` ("nil") is not equal to ("Optional("Waiting for notes… esc cancels")")
- `:1610` model condition not met before timeout

Then the Index out of range fatal error. The last run without it is 38601917702 at 2b7b330.

Impact: the crash kills the test process, so XCTest cases scheduled after it never run on macOS CI. Bundle, launch smoke, and install are skipped too (bob-cli-7h already skips them). The bob-cli-7n Blocks picker tests in BobMacCaptureTests (CaptureDependencyPanelTests) therefore have no complete macOS CI pass.

Root cause is not established. Likely suspects: an unguarded array index in the copy-card queued-digit path, or in the test's fixture loader, reached after the show-loader wait times out. Start by diffing 2b7b330..24e4bc5 in Sources/BobMacCapture/Refs* and Tests/BobMacCaptureTests/RefsPanelModelTests.swift.

Found by the bob-cli-7n land agent while checking Mac CI for the 7n.7 phase. Not caused by bob-cli-7n: the failure first appears at 24e4bc5, before f2a5cb5, and f2a5cb5 touches no Refs code.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/RefsPanelModelTests.swift::testQueuedDigitCopiesWhenTheShowLoaderReturns`

Deterministic: the same assertions at RefsPanelModelTests.swift:122/127/129/130/1610 and the same Index out of range crash appear on three consecutive CI runs at three different SHAs (38609278084 at 24e4bc5, 38610865626 at 734a5b0, 38617607253 at f2a5cb5), and the test has not passed on any run since 24e4bc5.

## Notes

[2026-10-23T21:17:42Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): testQueuedDigitCopiesWhenTheShowLoaderReturns passes with no Index out of range crash in Mac CI 40011724496 and the latest 40022625780 (bob-mac-capture 8674946 edited RefsPanelModelTests).

## +1 Evidence

> **+1** by `bob-cli-7w.land` · 2026-10-15 17:32:12 EDT
> **Observed since:** 2026-10-15 17:09:48 EDT
>
> Still failing at bob-mac-capture e959476 (bob-cli-7w.5): macOS CI run 38807458658 fails RefsPanelModelTests.testQueuedDigitCopiesWhenTheShowLoaderReturns (RefsPanelModelTests.swift:137 XCTAssertTrue, :140 [] != ["Copied Note 1"], :141 0 != 1, :1623 condition timeout); the same failure is in run 38750465645 at 9f58448.

> **+1** by `10n--code` · 2026-10-16 09:16:45 EDT
> **Observed since:** 2026-10-16 09:05:05 EDT
>
> Still failing on newer master: plan:202610/fix_mac_capture_install_build.md cites GitHub Actions run 38746202123 crashing with signal 5 (Swift/ContiguousArrayBuffer.swift:692: Fatal error: Index out of range) during RefsPanelModelTests.testQueuedDigitCopiesWhenTheShowLoaderReturns — same test and crash signature as this bead.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7p: RefsPanelModelTests queued-digit copy test fails and crashes xctest (Index out of range) on macOS CI since 24e4bc5 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:10n--code][1] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.10n.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
