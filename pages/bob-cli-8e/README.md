# Bead: bob-cli-8e — Template-area test failures on macOS CI (CaptureTemplate timeout, plain-newline and header-candidate assertions)

[Bead Pages](../README.md) / bob-cli-8e

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.10n--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.10n.md) · **Size:** large
**Created:** 2026-10-16 09:17:06 EDT · **Closed:** 2026-10-23 17:17:48 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7h][1] | Same CI runs fail both this bead's template tests and 7h's scroll paging assertions; fixes may collide in shared test fixtures |
| related | [bead:bob-cli-7p][2] | Same CI runs fail both this bead's template tests and 7p's RefsPanelModel copy crash; fixes may collide in shared test fixtures |
| related | [bead:bob-cli-8j][3] | Other tracked Refs/template XCTest failures in the same red macOS CI baseline |
| related | [bead:bob-cli-ad][4] | Different template-start node in the same red Mac CI baseline; avoid conflating the older template failures |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7h/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7p/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8j/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ad/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked).

macOS CI on master shows template-area test failures that match no existing
task bead (bob-cli-7p covers the RefsPanelModel copy crash, bob-cli-7h covers
the RefsInspectorScrollTests paging assertions):

- Runs 38750465645, 38807458658, 38813536247:
  `CaptureTemplatePresentationTests.testTemplateRowNeedIsQuietAndUsesBobsDiagnostic`
  times out.
- Run 38819681612:
  `BobMacCaptureTests.testTemplatePlainNewlineInsertsOnlyNewline` fails and
  `CapturePanelModelTests.testTemplateHeaderCandidateReachableWithPrimedCache`
  fails.

The Refs failures in those same runs (RefsInspectorScrollTests hosted-short-content,
RefsPanelModelTests queued-digit copy) are already tracked by bob-cli-7h and
bob-cli-7p and were corroborated there, not here.

Reported via plan:202610/fix_mac_capture_install_build.md step 3. Root causes
are unknown; per that plan these were not investigated here.

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/CaptureTemplatePresentationTests.swift::testTemplateRowNeedIsQuietAndUsesBobsDiagnostic`

The timeout repeated on three consecutive runs (38750465645, 38807458658,
38813536247), so it is a true failure, not a one-off flake. The two
38819681612 failures are single-observation and are recorded alongside because
they sit in the same template area, not because flakiness was ruled out for
them.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/CaptureTemplatePresentationTests.swift::testTemplateRowNeedIsQuietAndUsesBobsDiagnostic`

The CaptureTemplatePresentationTests timeout failed identically on three consecutive CI runs (38750465645, 38807458658, 38813536247), which rules out a one-off flake for that node. The two run-38819681612 failures are single-observation and kept in the same bead only because they sit in the same template area.

## Notes

[2026-10-23T21:17:48Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): testTemplateRowNeedIsQuietAndUsesBobsDiagnostic, testTemplatePlainNewlineInsertsOnlyNewline, and testTemplateHeaderCandidateReachableWithPrimedCache all pass in Mac CI 40011724496 and the latest 40022625780.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8e: Template-area test failures on macOS CI (CaptureTemplate timeout, plain-newline and header-candidate assertions) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
