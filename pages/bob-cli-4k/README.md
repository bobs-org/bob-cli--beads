# Bead: bob-cli-4k — Mac StartPending preview test times out, then passes on unchanged CI SHA

[Bead Pages](../README.md) / bob-cli-4k

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-4i.7.land` · **Size:** large
**Created:** 2026-10-05 19:39:17 EDT · **Closed:** 2026-10-25 10:11:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-67][1] | Same CI run 38010286522 on c4dc4b6; sibling fakeBob timing flake |
| related | [bead:bob-cli-9s][2] | same CapturePanelModelTests CI reds; 9s is a 75ms argv-count mismatch, 4k is the fakeBob live-preview timeout class |
| related | [bead:bob-cli-be][3] | Also CapturePanelModelTests on macOS CI, but 4k is the fake-bob live-preview timeout flake class; be is deterministic argv assertions |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-67/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9s/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-be/README.md

<!-- sase:links:end -->

## Description

Investigate Tests/BobMacCaptureTests/CapturePanelModelTests.swift::testStartPendingListPreviewsTrimmedDraftWithStartDisabled. CI run 37387930052 attempt 1 on 4344a542133f9a87046aad498be13b71905de6bc timed out at line 2484 after editing =~ to =~2; dropSummary remained nil and statusText stayed at the pending teaching hint. Attempt 2 on the identical SHA passed the test in 0.219s and the entire workflow. The completion epic did not edit CapturePanelModel.swift or this test. Determine the async request-ordering/cancellation or wait-predicate root cause, reproduce as possible, and fix the test or underlying start-preview behavior without masking real failures. Root cause is not established, so use large planning work. Proposing bead: bob-cli-4i.7.4 note #1. Evidence: file:explicit:4195ee7aa7e7a8f71e05656e and https://github.com/bobs-org/bob-mac-capture/actions/runs/37387930052.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CapturePanelModelTests.swift::testStartPendingListPreviewsTrimmedDraftWithStartDisabled`
- **Repro:** `swift test --filter CapturePanelModelTests.testStartPendingListPreviewsTrimmedDraftWithStartDisabled`

Observed 1 failure and 1 pass in two macOS CI attempts on the same SHA 4344a54: attempt 1 times out in 6.024s and reports nil Drop summary; attempt 2 passes in 0.219s. No isolated or forced-serial reproduction was attempted on this Linux host. Reported by bob-cli-4i.7.4 note #1 and independently checked during bob-cli-4i.7 landing.

## Notes

[2026-10-25T14:11:33Z · bob-cli-an.6.6.6.5.6.5.5.6.6.5] Non-reproducing flake, closed with evidence. testStartPendingListPreviewsTrimmedDraftWithStartDisabled passed on four consecutive master macOS CI runs with no recurrence in 15 days, each verified from CI logs: 40146325983 on 569cb36 passed 0.508s (run red only on inbox-route + save-scan tests), 40191681188 on 2b20d89 passed 0.550s (run red only on inbox-route + hidden-refresh tests), 40191868649 on 8fda38d passed 0.187s (run red only on the c0 hidden-refresh test), 40195734261 on 461f46c passed 0.226s with full suite 3087/0 green. Last failure of this exact test was 2026-10-10 run 38010286522 attempts 2-3 on c4dc4b6 (attempt 1 same SHA passed); the Oct-19 +1 corroborations covered sibling fakeBob wait-class tests, not this test. 461f46c is still master tip with no newer runs. No start-preview production or test code changed in between.

## +1 Evidence

> **+1** by `bob-cli-5s.land` · 2026-10-09 07:55:05 EDT
> **Observed since:** 2026-10-09 07:29:49 EDT
>
> Corroboration from bob-cli-5s.land, proposed by phases bob-cli-5s.2 (notes #2, #4) and bob-cli-5s.6 (note #2) of epic bob-cli-5s, which never edited CapturePanelModel.swift or its tests. The twin test CapturePanelModelTests.testClosePendingListPreviewsTrimmedDraftWithCloseDisabled timed out in its waitUntil (line 2533) on bob-mac-capture CI run 37862317922 attempts 1 and 3 (SHA eea838b), and failed twice then passed on identical tree 1e22464 during bob-cli-5s.6. Attempt 2 of run 37862317922 instead timed out testLaterBatchTaskIDPromptSuccessSplicesGlobalRangeAndKeepsCaptureContract (line 5309). All share the fakeBob-subprocess live-preview 'Condition not met before timeout' signature seen in pre-epic run 37386102989 (2026-10-05). The fix should cover the whole fakeBob live-preview wait class (Start/Close pending-list twins and batch ID prompt), not only the StartPending test. Run: https://github.com/bobs-org/bob-mac-capture/actions/runs/37862317922

> **+1** by `bob-cli-66.land` · 2026-10-09 22:07:15 EDT
> **Observed since:** 2026-10-09 21:40:46 EDT
>
> Corroboration from bob-cli-66.land; proposing bead bob-cli-66.5 note #2. bob-mac-capture CI run 38010286522 on identical SHA c4dc4b6: attempts 2 and 3 failed CapturePanelModelTests.testStartPendingListPreviewsTrimmedDraftWithStartDisabled at CapturePanelModelTests.swift:2484 ('Condition not met before timeout'; dropSummary nil, statusText still 'Type a task number after ~ — Start is disabled'); attempt 1 on the same SHA passed it. bob-cli-66 did not change the start-preview path. Run: https://github.com/bobs-org/bob-mac-capture/actions/runs/38010286522

> **+1** by `11q.w0--1` · 2026-10-19 10:40:08 EDT
> **Observed since:** 2026-10-19 10:33:08 EDT
>
> Independent reproduction on bob-mac-capture b2f24d05042a551d441ebcb142aa4dc5d5d15b22 (feat HIGHLIGHTS unify), macOS 26 SwiftPM CI run 39268390857. CapturePanelModelTests timed out with "Condition not met before timeout" in the same fakeBob live-preview wait class this bead already covers: testCloseLivePreviewDecodesFakeBobFixtureAndShowsCloseAction (5.018s, :3910), testClosePendingListPreviewsTrimmedDraftWithCloseDisabled (5.299s, :2998), testCloseSpanStaysOutOfCompletionGating (5.044s, :3894), testFailedCloseDryRunClearsStaleCard (5.361s, :2329), testRepresentationRefreshesStaleCloseTiming (10.083s, :3860/:3873), and testStartSuffixCaretRequestsNoCompletion (5.016s, :3543). Lint and Build passed; Test compiled (emit-module BobMacCaptureTests) and ran 2567 tests / 21 failures. Out of scope for plan:202610/refs_inspector_unified_highlights.md. https://github.com/bobs-org/bob-mac-capture/actions/runs/39268390857

> **+1** by `bob-cli-9v.land` · 2026-10-19 14:54:21 EDT
> **Observed since:** 2026-10-19 14:44:58 EDT
>
> Independent bob-cli-9v.land audit on bob-mac-capture 73d1106, CI run 39304814575: the six fakeBob preview wait nodes already listed by 11q.w0--1 fail again (CloseLivePreview, ClosePendingList, CloseSpanStaysOutOfCompletionGating, FailedCloseDryRun, RepresentationRefreshesStaleCloseTiming, StartSuffixCaretRequestsNoCompletion). The same nodes fail on pre-epic 5fe90ea, run 39283648975; 9v touches no capture production/test code. These baseline failures precede the new reading-room image fixture crash, which remains 9v work. Proposing bead: bob-cli-9v landing audit; no child proposal.
>
> **References:** file:explicit:172ae9fb0f75b6f6bb453599

## References

- file:explicit:4195ee7aa7e7a8f71e05656e
- file:explicit:172ae9fb0f75b6f6bb453599

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4k: Mac StartPending preview test times out, then passes on unchanged CI SHA [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.land][1] | Need target task scope and status for epic landing | 2 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.0e.cdx][3] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][4] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->
