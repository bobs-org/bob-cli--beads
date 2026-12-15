# Bead: bob-cli-8j — Six Refs\* XCTests fail on every bob-mac-capture macOS CI run since the rename card and Highlights Tabs epics

[Bead Pages](../README.md) / bob-cli-8j

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-8b.land` · **Size:** large
**Created:** 2026-10-16 11:57:34 EDT · **Closed:** 2026-10-23 17:17:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7h][1] | Other tracked Refs/template XCTest failures in the same red macOS CI baseline |
| related | [bead:bob-cli-7p][2] | Other tracked Refs/template XCTest failures in the same red macOS CI baseline |
| related | [bead:bob-cli-8e][3] | Other tracked Refs/template XCTest failures in the same red macOS CI baseline |
| related | [bead:bob-cli-9m][4] | Six Refs* XCTest failures that surface once the Test step compiles again |
| related | [bead:bob-cli-af][5] | Different Refs controller node; same test target and CI baseline |
| related | [bead:bob-cli-ag][6] | Different Refs model node; same test target and CI baseline |
| related | [bead:bob-cli-ci][7] | Earlier, different RefsPanel/Refs* macOS CI failure set in the same suites |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7h/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7p/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8e/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9m/README.md
[5]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-af/README.md
[6]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ag/README.md
[7]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ci/README.md

<!-- sase:links:end -->

## Description

Found by bob-cli-8b.land while separating epic-caused Mac CI failures from the pre-existing baseline. bob-mac-capture's macOS CI Test step fails on these six Refs* XCTests in every run from c2f9999 through 8e86b32 (runs 38906889451, 38915109255, 38918462775, 38920508536, 38921797357), and none is tracked by an existing bead (bob-cli-7p, bob-cli-7h, bob-cli-61, and bob-cli-67 cover other Refs tests; bob-cli-8e covers the template-area ones). They first appear after the bob-cli-7x rename card (9ac536c) and the bob-cli-84 Highlights Tabs work (94a4e58..1e2a9bd); both epics are closed.

Failures at 8e86b32 (run 38921797357):
- RefsFooterTests.testHintsCarryCopyAndScanShortcuts — RefsFooterTests.swift:15 footer hint string mismatch (the hint row now includes `⌘T Ta…`, the Tabs entry, which the expectation lacks).
- RefsInspectorLoaderTests.testCopyActionOpensCardAndCopiesItsSelectedRow — RefsInspectorTests.swift:602 "team_fit_review" != "today_report".
- RefsInspectorLoaderTests.testIntrinsicsDiscardDropsInFlightAndAllowsFutureLoads — RefsInspectorTests.swift:489 1 != 2.
- RefsPanelDesignTests.testRefsPanelStatesToPNG — RefsPanelDesignTests.swift:1200 XCTUnwrap RefsRowContent nil.
- RefsPanelModelTests.testRenameDuringScanFailsWithHumanBusyMessage — RefsPanelModelTests.swift:2278 condition timeout.
- RefsPanelModelTests.testRenameFieldPrefillsStemAndTakesFirstResponderWithTextSelected — RefsPanelModelTests.swift:374 XCTUnwrap NSTextView nil.

Impact: together with bob-cli-7p/7h/8e they keep master CI red, so Bundle, launch smoke, and install gates never run and new regressions hide in the noise (bob-cli-8b's own epic-caused failures were found only by diffing failure sets run by run). Fix each test or its production regression and confirm on a macOS CI run.

---

\## CI failure

- **Node:** `BobMacCaptureTests.RefsFooterTests/testHintsCarryCopyAndScanShortcuts (+5 more Refs* tests in description)`

Identical assertion failures at the same lines in five consecutive macOS CI runs on five different SHAs (c2f9999, cb4c01e, 3300128, ee08ca7, 8e86b32); several are deterministic string/value mismatches (footer hint text, copied row id), not timing.

## Notes

[2026-10-23T21:17:55Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): all six named Refs* tests (testCopyActionOpensCardAndCopiesItsSelectedRow, testHintsCarryCopyAndScanShortcuts, testIntrinsicsDiscardDropsInFlightAndAllowsFutureLoads, testRefsPanelStatesToPNG, testRenameDuringScanFailsWithHumanBusyMessage, testRenameFieldPrefillsStemAndTakesFirstResponderWithTextSelected) pass in Mac CI 40011724496 and the latest 40022625780.

## +1 Evidence

> **+1** by `bob-cli-9v.land` · 2026-10-19 14:54:28 EDT
> **Observed since:** 2026-10-19 14:44:58 EDT
>
> Independent bob-cli-9v.land baseline audit: pre-epic 5fe90ea run 39283648975 fails RefsInspectorLoaderTests.testIntrinsicsDiscardDropsInFlightAndAllowsFutureLoads at then-line 537 (Optional(7) versus Optional(8)). Same already-tracked invalidation node, observed before reading-room changes. Latest 73d1106 CI crashes earlier in the new image fixture test, so no claim that this baseline node passed or failed on the latest tree. Proposing bead: bob-cli-9v landing audit; no child proposal.
>
> **References:** file:explicit:172ae9fb0f75b6f6bb453599

## References

- file:explicit:172ae9fb0f75b6f6bb453599

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8j: Six Refs* XCTests fail on every bob-mac-capture macOS CI run since the rename card and Highlights Tabs epics [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][1] | Check whether the mac CI Refs failures are this closed umbrella | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
