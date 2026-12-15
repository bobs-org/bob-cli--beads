# Bead: bob-cli-bg — HighlightsSaveKeyMonitorTests cannot compile because HighlightsSaveKeyEvent lacks the memberwise initializer

[Bead Pages](../README.md) / bob-cli-bg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.land.md) · **Size:** small
**Created:** 2026-10-24 11:44:43 EDT · **Closed:** 2026-10-25 07:40:32 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bh][1] | Both originate in Mac Highlights-save commit 72cd721; distinct docs-budget and XCTest compile failures |
| related | [bead:bob-cli-bi][2] | Distinct compile defects from the same save-scan commit; bi now masks bg XCTest acceptance |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bh/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bi/README.md

<!-- sase:links:end -->

## Description

Proposed by lander bob-cli-an.6.6.6.5.6.land during post-start integration review (not a child phase proposal). bob-mac-capture commit 72cd721e591a02cd686af3951fcbbdb41d22f6ae, CI https://github.com/bobs-org/bob-mac-capture/actions/runs/40107118870: Test fails compiling Tests/BobMacCaptureTests/HighlightsSaveKeyMonitorTests.swift:145-152. The commandS helper calls HighlightsSaveKeyEvent(charactersIgnoringModifiers:command:shift:option:control:isARepeat:), but Sources/BobMacCapture/HighlightsSaveKeyMonitor.swift declares only init(_ event: NSEvent) inside the struct, suppressing the synthesized memberwise initializer. Errors: extra arguments at positions 2-6 and cannot convert String to NSEvent. Add an explicit value initializer or move the NSEvent initializer into an extension, keeping the fixture and production event conversion behavior intact. Run portable-check, Mac scratch bundle/typecheck, and macOS XCTest CI; do not weaken or remove tests. Prior epic fix SHA 9759771 passed all 2966 tests, including all three capture argv regressions (run 40105623623). This later commit is by standalone agent a6 and no active epic or existing task owns its cause; all-status searches and recent-task sweep found no duplicate.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/HighlightsSaveKeyMonitorTests.swift::commandS`

Deterministic Swift compile error: a custom initializer inside the struct suppresses the synthesized memberwise initializer used by the new tests. CI fails before any XCTest executes.

## Notes

[2026-10-25T11:40:32Z · bob-cli-an.6.6.6.5.6.5.land] Fixed by batch-7 phase bob-cli-an.6.6.6.5.6.5.4, bob-mac-capture c5d560c: HighlightsSaveKeyEvent.init(_ event: NSEvent) moved into an extension, restoring the memberwise initializer the commandS helper calls; event conversion and all test assertions unchanged. Lander verified on master 569cb364 (contains c5d560c and bi's a49a08b): macOS CI https://github.com/bobs-org/bob-mac-capture/actions/runs/40146325983 compiles every XCTest target and executes 3087 tests; HighlightsSaveKeyMonitorTests passes 4/4 (testAKeyAndFakeClockRequestOneHighlightsSaveScan, testMonitorRequiresSettingFrontmostAppAndAccessibility, testSaveOutsideLibraryDisarmsWithoutScanning, testWorkspaceChangesResyncTheMonitorWithoutPrompting) and RefsCoreTests.HighlightsSaveKeyTests 1/1. The run's two failures are unrelated, separately owned tasks bob-cli-bv and bob-cli-bw.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bg: HighlightsSaveKeyMonitorTests cannot compile because HighlightsSaveKeyEvent lacks the memberwise initializer [closed]"]
```

## Dependencies

- **Depends on:** [bob-cli-bi](../bob-cli-bi/README.md) ✓ · ⧖ 2026-10-24

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.4][1] | Need Mac save-key task defect detail | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][2] | Need current status and notes of batch-7 target tasks and the bi prerequisite | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md

<!-- sase:referenced-by:end -->
