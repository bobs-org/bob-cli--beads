# Bead: bob-cli-pt — bob-mac-capture master CI: testHighlightsTaskFallbackShowKeepsTabsAndBannerUntilLibraryRestores expects query "small" but the model restores "small\_reading" (since 62302372)

[Bead Pages](../README.md) / bob-cli-pt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-pq.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pq.land/README.md) · **Size:** small
**Created:** 2026-11-23 15:21:39 EST · **Closed:** 2026-11-27 10:07:56 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-pq.6][1] | pq.6 note #3 first reported the RefsPanelModelTests compile errors that blocked the epic's Mac test run |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-pq/bob-cli-pq.6.md

<!-- sase:links:end -->

## Description

Found by the bob-cli-pq land agent while verifying the epic's Mac tests (bob-cli-pq.6 note #3 first reported the compile half). Not caused by bob-cli-pq: both failures come from bob-mac-capture 62302372 ("feat(highlights): open reading task headlessly via Ctrl+Return", agent 1fm, no bead). bob-mac-capture master CI has been red on every push since then (runs 45227361015, 45234472802, 45250101853).

1. **Compile half (fixed during the bob-cli-pq landing).** Tests/BobMacCaptureTests/RefsPanelModelTests.swift:2916 and :2935 used `XCTAssertEqual(await first.value, …)`, which the macOS 26 toolchain rejects ("'async' property access in an autoclosure that does not support concurrency"). That stopped the whole test target from compiling. The bob-cli-pq landing commit binds `let firstResult = await first.value` first.

2. **Remaining true failure.** With the compile fix, exact-SHA run https://github.com/bobs-org/bob-mac-capture/actions/runs/45255052132 (snapshot 2557ce113fe17f9c700538aba3f1ac72f0bfc982) executed 5157 tests with 1 skipped and exactly 1 failure:
   `RefsPanelModelTests.testHighlightsTaskFallbackShowKeepsTabsAndBannerUntilLibraryRestores`. At RefsPanelModelTests.swift:2967, `XCTAssertEqual failed: ("small_reading") is not equal to ("small")`.
   The test calls `setQuery("small_reading")`, opens the highlightsTaskFallback presentation (which clears the query), then reopens `.library` and expects the restored query to be `"small"`. The model restores the query it saved, `"small_reading"`. The expectation looks like a copy error. Confirm the intended restore semantics in RefsPanelModel.prepareForPresentation before changing the test or the model. Bundle, signature, launch smoke, and install gates are skipped until Test passes.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/RefsPanelModelTests.swift::RefsPanelModelTests.testHighlightsTaskFallbackShowKeepsTabsAndBannerUntilLibraryRestores`

Deterministic value mismatch ("small_reading" vs "small") from a fixed setQuery input with no timing in the asserted path; master CI has failed since 62302372 on every run (first at compile, now at this assertion).

## Notes

[2026-11-24T22:09:23Z · 1ft--2] Exact-SHA run 45494625514 on landed 55f421343660ec64f0f8eb6b2a0b58aae244316b shows the same single failure: RefsPanelModelTests.testHighlightsTaskFallbackShowKeepsTabsAndBannerUntilLibraryRestores at RefsPanelModelTests.swift:2967 XCTAssertEqual (small_reading vs small). Lint and Build passed; Bundle/Verify/Launch/Install skipped per known red pattern. No other Swift test failed.

[2026-11-25T09:32:23Z · bob-cli-pw.8.1.land] Verified resolved during bob-cli-pw.8.1 landing audit: Mac commit 36b3e4aa corrects the expected restored query to small_reading, matching the test input and prepareForPresentation stash/restore behavior. Current Mac 284417d7 exactly matches passing snapshot 3f4fcf361976aac2f1c69c168564bc94f40697b4 (tree 4263a2ce0ef40a450eefa9e67ae2f6b613ee520b). GitHub run 45580348007 has successful Test and all dependent Bundle/Verify/Launch/Install steps. No new test run or source edit in this lander turn; this is independently checked existing commit/tree/CI evidence.

[2026-11-27T15:07:56Z · 1h4] Triage 2026-11-27: bob-mac-capture 36b3e4aa makes RefsPanelModelTests.swift:2967 expect small_reading; note #2 records CI run 45580348007 green on all steps.

## +1 Evidence

> **+1** by `1ft--1` · 2026-11-24 16:46:53 EST
> **Observed since:** 2026-11-24 16:45:28 EST
>
> Independent reproduction on throwaway precommit snapshot SHA d97c1e13a7c8be954c452e271f76c6681c77e586 (ci/precommit/54e138dc53fc3e2c467ee2a227a8374b, GitHub Actions run 45490752686). macOS 26 SwiftPM Test failed only at BobMacCaptureTests.RefsPanelModelTests testHighlightsTaskFallbackShowKeepsTabsAndBannerUntilLibraryRestores; Lint, Build, and later skipped bundle/install gates matched the known master-red pattern. Branch was deleted after the check. No other Swift test failed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-pt: bob-mac-capture master CI: testHighlightsTaskFallbackShowKeepsTabsAndBannerUntilLibraryRestores expects query \"small\" but the model restores \"small_reading\" (since 62302372) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ft--1][1] | Need the candidate report for the known RefsPanelModelTests master CI failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ft.md

<!-- sase:referenced-by:end -->
