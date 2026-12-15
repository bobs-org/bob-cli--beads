# Bead: bob-cli-d4 — RefsPanelModelTests.testHighlightsKeySelectsCurrentTab intermittently times out on unchanged macOS CI SHA

[Bead Pages](../README.md) / bob-cli-d4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.6.land.md) · **Size:** large
**Created:** 2026-10-27 13:28:33 EDT · **Closed:** 2026-10-27 20:36:32 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ci][1] | Same test node, but ci repaired deterministic currentID/snapshot value bugs; d4 records an exact-SHA intermittent model-condition timeout with unknown synchronization root cause |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ci/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `BobMacCaptureTests.RefsPanelModelTests::testHighlightsKeySelectsCurrentTab`
- **Repro:** `swift test (full macOS CI suite)`

Batch-18 landing verification, 2026-10-27.
Found while auditing phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.6.4.
Node: BobMacCaptureTests.RefsPanelModelTests::testHighlightsKeySelectsCurrentTab
Landed SHA: 3dbbbf9305b06e0c8eeec962206b937c5555b5f2
Run: https://github.com/bobs-org/bob-mac-capture/actions/runs/40538557703
Attempt 1: Test failed at 2026-10-27T16:22:19Z; one five-second model condition timeout.
Attempt 2: explicitly reran the failed job without changing the SHA; Test passed, 2026-10-27T17:19:34Z through 17:27:08Z. Bundle/install still pending when this evidence was captured.
Observed failure rate on this exact SHA: 1/2 full-suite runs. Serial reproduction was not attempted. No claim about long-run failure probability.
Independent control: precommit run 40533608326 at 7153c48fb98d8ebcc3fbaf75def4f85f1638188e passed this node in 0.192 seconds; git diff 7153c48..3dbbbf9 is empty across the entire tree.
Closed bob-cli-ci previously repaired dropped currentID and stale willSet snapshot reads. Those fixes remain; this timeout does not establish a recurrence of those value bugs. Investigate pending refresh versus preview snapshot publication and the three waitForModel predicates without weakening assertions.
No credible causal active epic: batch 18 changed only Copy row presentation and images in Mac sources; its commit did not edit RefsPanelModel or this test. d3 changes source hint wording, not this test state machine.

macOS 26 SwiftPM	Test	2026-10-27T16:21:06.3438650Z /Users/runner/work/bob-mac-capture/bob-mac-capture/Tests/BobMacCaptureTests/RefsPanelModelTests.swift:6364: error: -[BobMacCaptureTests.RefsPanelModelTests testHighlightsKeySelectsCurrentTab] : failed - model condition not met before timeout
macOS 26 SwiftPM	Test	2026-10-27T16:21:06.4388080Z Test Case '-[BobMacCaptureTests.RefsPanelModelTests testHighlightsKeySelectsCurrentTab]' failed (5.175 seconds).

## Notes

[2026-10-28T00:36:32Z · bob-cli-dd.land] Verified dd.1 landed commit 88757e97c4d761e4fbbf4829c1ed6badb7db36af and source flow: initial snapshot precedes Git-date backfill; bounded wait plus gated-fetcher test stabilizes preview mutation. Original five-second model predicates and selectedID/preselectedID/currentID/filter/unavailable assertions remain. Downloaded and inspected landed CI run 40607856306, job 122551741212, attempt 1: both testHighlightsKeySelectsCurrentTab and testHighlightsKeySelectsCurrentTabAfterGitBackfill pass, full Test passes, and Check scripts, Lint, Build, Bundle, Verify plist/signature, Launch smoke, Install/reinstall all success; only diagnostic/hang uploads skipped. Earlier focused run 40603214971/job 122536219184 contains 40 passes across both nodes (20 repetitions each); its later full-suite cancellation was superseded by fully passing snapshot run 40605209440 and this landed run. No linked-repo non-epic drift since dd began.

## References

- file:explicit:8f63ebf1b7cb1b1b8ecba607

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-d4: RefsPanelModelTests.testHighlightsKeySelectsCurrentTab intermittently times out on unchanged macOS CI SHA [closed]"]
```
