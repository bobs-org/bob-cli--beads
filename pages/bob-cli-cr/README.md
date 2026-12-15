# Bead: bob-cli-cr — bob-mac-capture macOS CI: testQueuedCodeKeyCopiesWhenCatalogReturns fails on every master run since c7a5f37

[Bead Pages](../README.md) / bob-cli-cr

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md) · **Size:** large
**Created:** 2026-10-26 15:31:06 EDT · **Closed:** 2026-10-27 02:57:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cc][1] | cc.9 c7a5f37 introduced the failing test and code picker wiring |
| related | [bead:bob-cli-ci][2] | ci fixed the other RefsPanel Highlights-key tests; cr is the remaining red RefsPanel test on master |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cc/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ci/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `BobMacCaptureTests.RefsPanelModelTests/testQueuedCodeKeyCopiesWhenCatalogReturns`

bob-mac-capture macOS CI has failed this test on every master run since c7a5f37
("feat(refs): wire Copy card code picker and preview well", bob-cli-cc.9): runs
40365325905 (c7a5f37), 40376353485 (bdeb4aa), 40383389151 (d05f5a5), and 40384861340
(591e4fe). On 591e4fe it is the only failing test in the 3147-test suite.

Failure (RefsPanelModelTests.swift:1421 and :1425): after `c` queues the code picker
and Return is pressed before the delayed catalog (80 ms) returns, the pasteboard gets
the 3-line makefile block (`build:\n\tswift build\n\tswift test`) instead of the
14-line yaml `refresh:` block, and the confirmation reads "Copied makefile · 3 lines"
instead of "Copied yaml · 14 lines".

Deterministic, not a flake: identical assertion values on four consecutive runs across
three different SHAs. Decide whether the queued-Return default-selection policy
regressed or the expectation (fixture order in `codeResponse`) is outdated, record the
evidence, then fix that side without weakening the assertions. The Mac host has only
Command Line Tools (no XCTest): verify via `just portable-check`, the scratch
`bundle.sh` + `just typecheck-tests` run on the mac, then master CI.

Found by the batch-14 lander (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land) while checking
macOS CI for bob-cli-ci. Owning epic bob-cli-cc closed at 2026-10-26T19:10Z without
recording it.

---

\## CI failure

- **Node:** `BobMacCaptureTests.RefsPanelModelTests/testQueuedCodeKeyCopiesWhenCatalogReturns`

Identical assertion values (makefile block instead of yaml block) on four consecutive master runs across three SHAs: 40365325905, 40376353485, 40383389151, 40384861340.

## Notes

[2026-10-27T06:57:17Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land] Fixed by batch-15 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.4, bob-mac-capture f2513d2 (test(refs): correct queued-Return code picker expectations). Root cause: the expectation was outdated, not a regression. With no Highlights page, RefsCodePicker.initialSelection selects block 1 per plan:202610/ref_code_block_copy.md, and refs-code.json's block 1 is the 3-line makefile. The test now asserts the exact makefile payload, and a new page-7 Highlights-tab case keeps the exact 14-line YAML coverage. Production Swift and the fixture are unchanged. LANDER CHECK of the landed SHA: bob-mac-capture CI run 40396107283 on f2513d2 concluded success. Both testQueuedCodeKeyCopiesFirstBlockWhenCatalogReturnsWithoutPage and testQueuedCodeKeyCopiesPageBlockWhenCatalogReturnsFromHighlightsTab passed, as did the full suite (0 failures) and runs 40403165310 and 40407215560 that followed. Later master runs (906a7df onward) fail at the Build step for an unrelated compile break, filed as bob-cli-cz.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cr: bob-mac-capture macOS CI: testQueuedCodeKeyCopiesWhenCatalogReturns fails on every master run since c7a5f37 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][1] | Confirm target task closed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
