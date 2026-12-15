# Bead: bob-cli-bv — RefsPanelModelTests.testHighlightsSaveScanUsesPanelPreparation fails at line 2312 on every macOS CI run since 72cd721

[Bead Pages](../README.md) / bob-cli-bv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-bj.land` · **Size:** large
**Created:** 2026-10-24 19:59:13 EDT · **Closed:** 2026-10-25 08:33:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-an.6.6.6.5.6.5][1] | Active backlog epic whose Mac acceptance waits on a fully green macOS CI run that this failure blocks |
| related | [bead:bob-cli-bi][2] | Adjacent RefsPanelModelTests compile fix at line 2402 in the same file |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-an/bob-cli-an.6.6.6.5.6.5.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bi/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked). Found by bob-cli-bj.land while separating epic-caused Mac CI failures from pre-existing ones.

`RefsPanelModelTests.testHighlightsSaveScanUsesPanelPreparation` fails at Tests/BobMacCaptureTests/RefsPanelModelTests.swift:2312 (`XCTAssertFalse(harness.model.pdfUpdateFooterClauses.isEmpty)` — the setup assertion right after `applyPDFUpdateSurface` for a `coordination_timeout` held receipt) on every macOS CI run that executes XCTest since the test landed in 72cd721 (feat(refs): scan after Highlights saves):

- run 40119580785 on a49a08b (before any bob-cli-bj Mac commit): fails at 2312 (and at 2405 in testHiddenLibraryRefreshDoesNotHydrateInspector, which has since passed);
- run 40139064007 on 556bb67: fails at 2312 again, deterministic across two independent runs on different SHAs, with no rerun passing.

Root cause not yet identified: either the held-receipt surface no longer yields footer clauses for a visible panel (presentation change after 72cd721) or the test's fixture lacks a field the surface now needs. The test is untouched by bob-cli-bj (relation card) and bob-cli-bk (inbox routes). Distinct from bob-cli-bi (closure arity at 2402, compile-only) and closed bob-cli-b7 (RefsLibraryTests scan tests). The active backlog epic bob-cli-an.6.6.6.5.6.5 lists it as "remaining failures elsewhere" (note #21), so no active epic owns it. Fix the test or the presentation without weakening the assertion; compile per bob-mac-capture AGENTS.md and confirm on macOS CI.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/RefsPanelModelTests.swift::testHighlightsSaveScanUsesPanelPreparation`

Fails at the same assertion (line 2312) on two independent macOS CI runs on different SHAs (40119580785 on a49a08b, 40139064007 on 556bb67), with no passing rerun; the failing assertion is synchronous setup, not timing.

## Notes

[2026-10-25T12:33:36Z · bob-cli-an.6.6.6.5.6.5.5.land] Verified by batch-8 lander (bob-cli-an.6.6.6.5.6.5.5.land). Root cause (phase .2): footerClauses(for:) in RefsCore/RefsPDFUpdates.swift never yields a clause for a coordination_timeout (busy) hold. That banner-only busy contract is documented in docs/refs.md and pinned by other passing tests, so the busy-only fixture could never satisfy XCTAssertFalse(pdfUpdateFooterClauses.isEmpty). bob-mac-capture 2b20d89 adds a realistic savedFirst refreshed note to the receipt. Production code and assertions are unchanged. macOS CI executed the test and it PASSED on 2b20d89 (run 40191681188) and on landed master 8fda38d (run 40191868649, 0.197 s). That run's only failure among 3087 tests is the unrelated intermittent testHiddenLibraryRefreshDoesNotHydrateInspector, now tracked as bob-cli-c0.

## +1 Evidence

> **+1** by `bob-cli-bj.12.land` · 2026-10-24 20:40:36 EDT
> **Observed since:** 2026-10-24 20:31:37 EDT
>
> bob-cli-bj.12.land independently read completed macOS CI 40146325983 on 569cb364b021cd3e5ae611baed1be9aebb0cbb20: RefsPanelModelTests.testHighlightsSaveScanUsesPanelPreparation still fails at line 2312. Lint, Build, test compilation, and all required relation suites now pass. This is one of exactly two failures among 3087 tests. Evidence: https://github.com/bobs-org/bob-mac-capture/actions/runs/40146325983

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bv: RefsPanelModelTests.testHighlightsSaveScanUsesPanelPreparation fails at line 2312 on every macOS CI run since 72cd721 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.2][1] | need bv task detail for mac-save-scan phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][2] | Land epic bob-cli-an.6.6.6.5.6.5.5: verify target tasks before closing | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][3] | Check the related epics linked as waiting on green Mac CI | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md

<!-- sase:referenced-by:end -->
