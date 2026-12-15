# Bead: bob-cli-ag — RefsPanelModelTests.testTabSwitchUsesTheSwitcherPreselectionOnceOnTheNextShow times out and selects the wrong row

[Bead Pages](../README.md) / bob-cli-ag

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-a8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a8.land.md) · **Size:** large
**Created:** 2026-10-20 19:06:14 EDT · **Closed:** 2026-10-23 17:18:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8j][1] | Different Refs model node; same test target and CI baseline |
| related | [bead:bob-cli-af][2] | Both fixes may touch RefsPanelModelTests and panel show/hide sequencing |
| related | [bead:bob-cli-ao][3] | Sibling baseline macOS CI failure keeping the same Test step red |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8j/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-af/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ao/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture. Proposing bead: bob-cli-a8 landing audit. The test times out waiting for its model condition, then lines 3085 and 3092 select ref/books/small_book.md instead of ref/blogs/small_opened.md. It exercises selecting a Highlights tab then the one-time preselection on the next ordinary .library show. Investigate the fake reader/opener sequencing against remembered Tabs selection, and preserve the separate new .panelSwitch keep-view contract. Reproduces identically in macOS CI runs 39499997621 at 785508c before the first epic commit, 39505351980 at e99cec6, and 39511067813 at 1d5735a. Root cause unconfirmed, so size large. Not among bob-cli-8j's six listed failures; that task is related only by test target. No causal active epic. Evidence artifact contains diagnostics and run URLs.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/RefsPanelModelTests.swift::testTabSwitchUsesTheSwitcherPreselectionOnceOnTheNextShow`

Identical failure on three consecutive observed states: pre-epic 785508c (run 39499997621), e99cec6 (39505351980), and 1d5735a (39511067813). No passing rerun observed.

## Notes

[2026-10-23T21:18:28Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by bob-mac-capture 8674946 (RefsPanelModel.swift:3181 sets tabsSelectionConsumed). testTabSwitchUsesTheSwitcherPreselectionOnceOnTheNextShow passes in Mac CI 39998376587, 40011724496, and the latest 40022625780.

## References

- file:explicit:78b480232df324bc6ff25313

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ag: RefsPanelModelTests.testTabSwitchUsesTheSwitcherPreselectionOnceOnTheNextShow times out and selects the wrong row [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
