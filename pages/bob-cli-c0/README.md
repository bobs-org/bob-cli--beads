# Bead: bob-cli-c0 — RefsPanelModelTests.testHiddenLibraryRefreshDoesNotHydrateInspector intermittently records a ref show on macOS CI

[Bead Pages](../README.md) / bob-cli-c0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md) · **Size:** large
**Created:** 2026-10-25 08:31:20 EDT · **Closed:** 2026-10-25 09:29:40 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-67][1] | Sibling intermittent Refs model refresh-sequencing flake on macOS CI (extra ref list call); may share refresh/follow-up timing causes |
| related | [bead:bob-cli-bi][2] | Earlier compile fix to this same test (closure arity at the waitForModel call); its note #1 records this test passing on 569cb36 |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-67/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bi/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/RefsPanelModelTests.swift::testHiddenLibraryRefreshDoesNotHydrateInspector`
- **Repro:** `swift test --filter RefsPanelModelTests.testHiddenLibraryRefreshDoesNotHydrateInspector (macOS 26; also observe the full CI suite)`

Proposing bead: bob-cli-an.6.6.6.5.6.5.5.land (lander of epic bob-cli-an.6.6.6.5.6.5.5), found while verifying that epic's macOS CI acceptance for bob-cli-bv / bob-cli-bw. Not caused by that epic: the epic touched only `testHighlightsSaveScanUsesPanelPreparation`'s fixture (2b20d89) and `CapturePanelModel.dispatchCapture` (8fda38d), neither of which this test exercises.

`RefsPanelModelTests.testHiddenLibraryRefreshDoesNotHydrateInspector` intermittently fails its final `XCTAssertFalse(record.contains("argv=ref show"))` on macOS CI: a hidden-panel library refresh is observed to have spawned `bob ref show` (inspector hydration) within the 100 ms post-refresh sleep.

Observations (bob-mac-capture, macOS 26 SwiftPM job, full 3087-test suite):
- FAIL run 40119580785 on a49a08b (line 2405 at that SHA; same assertion) — recorded in bob-cli-bv's description.
- pass run 40139064007 on 556bb67; pass run 40146325983 on 569cb36 (0.222 s, per bob-cli-bi note #1).
- pass run 40191681188 on 2b20d89.
- FAIL run 40191868649 on 8fda38d at Tests/BobMacCaptureTests/RefsPanelModelTests.swift:2414 (0.255 s). 8fda38d changes only Sources/BobMacCapture/CapturePanelModel.swift relative to 2b20d89, so the test and the Refs code under test are unchanged between the pass and the fail. This is the run's only failure among 3087 tests, so it alone keeps that run red.

Observed fail rate: 2 of 5 executed runs. Serial or isolated reproduction was not tried (Athena's Mac has Command Line Tools without XCTest).

Root cause not established. `RefsPanelModel.panelIsVisible` defaults to `{ false }` (RefsPanelModel.swift:513), and the test sets it to `{ false }` again after `prepareForPresentation()`, so the guess that hydration starts while the panel briefly counts as visible does not hold on its face. Candidates to check: a hydration task started by `prepareForPresentation()` / `restoreLastViewForPresentation()` or by the initial snapshot (`waitForSnapshot`) that is still in flight when `refresh(reason: .manual)` runs, and a `ref show` spawned by a selection restored from the first snapshot. Find which code path issues the `ref show`, then fix the model's hidden-panel guard or the test's ordering. Do not delete the assertion or only lengthen sleeps.

Run URLs:
- https://github.com/bobs-org/bob-mac-capture/actions/runs/40191868649 (fail)
- https://github.com/bobs-org/bob-mac-capture/actions/runs/40191681188 (pass)
- https://github.com/bobs-org/bob-mac-capture/actions/runs/40119580785 (fail)

## Notes

[2026-10-25T13:29:40Z · bob-cli-an.6.6.6.5.6.5.5.6.land] Fixed by batch 9 phase bob-cli-an.6.6.6.5.6.5.5.6.3 in bob-mac-capture 461f46c. Root cause: prepareForPresentation() calls inspectorRequested() unconditionally, which schedules the 120 ms debounced RefsInspectorLoader load. The loader never checked visibility, so it fired ref show while the panel was hidden. The loader now checks shouldHydrate (wired to panelIsVisible) at fire time. The test is unchanged and the assertion keeps full strength. macOS CI run 40195734261 on landed 461f46c: 3087 tests, 0 failures; testHiddenLibraryRefreshDoesNotHydrateInspector passed in 0.431 s.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-c0: RefsPanelModelTests.testHiddenLibraryRefreshDoesNotHydrateInspector intermittently records a ref show on macOS CI [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.3][1] | Need defect details for mac hidden refresh flake | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][2] | Confirm target task closures and new follow-up statuses after landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md

<!-- sase:referenced-by:end -->
