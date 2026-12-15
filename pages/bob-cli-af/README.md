# Bead: bob-cli-af — RefsPanelModelTests.testPanelVisibilityChangeFiresWhenShownAndHidden sees duplicate hide notifications

[Bead Pages](../README.md) / bob-cli-af

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-a8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a8.land.md) · **Size:** small
**Created:** 2026-10-20 19:06:09 EDT · **Closed:** 2026-10-23 17:18:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8j][1] | Different Refs controller node; same test target and CI baseline |
| related | [bead:bob-cli-ag][2] | Both fixes may touch RefsPanelModelTests and panel show/hide sequencing |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8j/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ag/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture. Proposing bead: bob-cli-a8 landing audit. CI line 27 expects two visibility callbacks after controller.show() and controller.hide(), but receives three. Introduced with the Highlights Command-T entry changes 785508c before the first a8 commit. RefsPanelController.hide calls panel.orderOut and then onVisibilityChange; makePanelIfNeeded installs onResignKey -> hide, so hiding a key panel reenters hide and publishes another callback. Make hide visibility publication idempotent/reentrancy-safe while preserving model/card cleanup and the Highlights takeover registration. Add or retain narrow regression coverage. This failure appears in pre-epic CI 39499997621, e99cec6 CI 39505351980, and current CI 39511067813. No semantic duplicate among 7h/8j or causal active epic. Small: the call chain and duplicate publication are identifiable in source. Assess the AppKit reentrancy in a Mac test rather than merely changing the expected count.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/RefsPanelModelTests.swift::testPanelVisibilityChangeFiresWhenShownAndHidden`

Identical failure on three consecutive observed states: pre-epic 785508c (run 39499997621), e99cec6 (39505351980), and 1d5735a (39511067813). No passing rerun observed.

## Notes

[2026-10-23T21:18:21Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by bob-mac-capture 8674946 (RefsPanelController.hide() isHiding re-entry guard, RefsPanel.swift:168). testPanelVisibilityChangeFiresWhenShownAndHidden passes in Mac CI 39998376587, 40011724496, and the latest 40022625780.

## References

- file:explicit:78b480232df324bc6ff25313

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-af: RefsPanelModelTests.testPanelVisibilityChangeFiresWhenShownAndHidden sees duplicate hide notifications [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
