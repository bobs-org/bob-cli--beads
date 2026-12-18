# Bead: bob-cli-10x — bob-mac-capture macOS CI fails 4 snippet tests in CaptureSnippetPickerTests and CaptureSnippetSessionIntegrationTests

[Bead Pages](../README.md) / bob-cli-10x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10s.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10s.land/README.md) · **Size:** large
**Created:** 2026-12-18 16:36:15 EST

## Description

\## CI failure

- **Node:** `BobMacCaptureTests.CaptureSnippetPickerTests/{testHeightPolicyAndEyeLineStayStableDuringFiltering,testReturnAndTabInsertCapitalizedVariantWithoutSubmittingAndSingleStepUndo} + BobMacCaptureTests.CaptureSnippetSessionIntegrationTests/{testFallbackAndExitOnlyExpansionDoNotShowFieldCapsule,testNestedExpansionAdvancesRetreatsAndUndoRestoresPriorSession}`

Reproduces identically (12 assertion failures across 4 tests) on three consecutive GitHub Actions `macOS 26 SwiftPM` runs in `bobs-org/bob-mac-capture` with zero flakiness:

- Clean base `9c13d653f4f94303711141f20a084347703b2ec5` (`dev-q.4.1.5` snippet docs/signposts): https://github.com/bobs-org/bob-mac-capture/actions/runs/50382004303
- Current `master` `8670935d3f28588d7207b1566333220efe7723e9` (`bob-cli-10s.5` docs-only commit): https://github.com/bobs-org/bob-mac-capture/actions/runs/50384722959
- `macos-ci-check` snapshot `15d7ec430b0058a1e25405102e70f5d3726ccad1`: https://github.com/bobs-org/bob-mac-capture/actions/runs/50384904371

Introduced by `dev-q.4.1` snippet commits (`eb37c242` / `bc5845a8` / `9c13d653`); exact assertions from run `50384722959`:
1. `CaptureSnippetPickerTests.swift:335` (`testHeightPolicyAndEyeLineStayStableDuringFiltering`): `XCTAssertEqualWithAccuracy failed: ("619.0") is not equal to ("608.0") +/- ("0.5")`
2. `CaptureSnippetPickerTests.swift:408` (`testReturnAndTabInsertCapitalizedVariantWithoutSubmittingAndSingleStepUndo`): `XCTAssertFalse failed`
3. `CaptureSnippetSessionIntegrationTests.swift:179,184` (`testFallbackAndExitOnlyExpansionDoNotShowFieldCapsule`): `XCTAssertTrue failed`; `XCTAssertEqual failed: ("--") is not equal to ("—")`
4. `CaptureSnippetSessionIntegrationTests.swift:125,132,133,135,141,142,143,144` (`testNestedExpansionAdvancesRetreatsAndUndoRestoresPriorSession`): 8 assertions (`{6, 3}` vs `{5, 3}`, `"child end"` vs `"demo end"` / `"outer"`, field indicator `2/2` vs `1/2` / `nil`).

Proposed by `bob-cli-10s.5` (Note #2), independently verified on `master` CI run `50384722959` by the `bob-cli-10s` land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10x: bob-mac-capture macOS CI fails 4 snippet tests in CaptureSnippetPickerTests and CaptureSnippetSessionIntegrationTests [open]"]
```
