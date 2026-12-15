# Bead: bob-cli-pv — Property-editor e2e focus click at (360,24) hits Obsidian's window close button at 390px

[Bead Pages](../README.md) / bob-cli-pv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-pf.5.1.land` · **Size:** small
**Created:** 2026-11-23 20:20:04 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ox][1] | Adjacent real-Obsidian e2e window-focus defect (Settings window left active); same focus/activeWindow area |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ox/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `bob-plugins scripts/obsidian-property-editor-e2e-diagnostics.cjs focusApplicationWindow`

Proposed by bob-cli-pf.5.1.7 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-pf.5.1 land agent.

`focusApplicationWindow` in bob-plugins `scripts/obsidian-property-editor-e2e-diagnostics.cjs` (called at startup and by `openPropertyEditor` before every modal open in `scripts/obsidian-property-editor-e2e.cjs`) dispatches a CDP left click at the fixed viewport point (360, 24) to wake Chromium focus under Xvfb.

Repro: in the real-Obsidian property-editor runner, set the viewport to 390 px (the parity/surfaces screenshot matrices use `[390, "light"|"dark"]`), then close and reopen the Property Editor. The reopen's focus click drops the CDP session. pf.5.1.7 worked around it by restoring the 1400/light viewport after narrow captures before any further reopen.

Root cause (from the acceptance screenshots in artifact file:explicit:62ca3f23086f9033d49ae4ef): Obsidian's frameless title bar draws minimize at x~277 and maximize at x~323 in a 390 px window, so the ~46 px close button spans roughly x=344-390 at y<40. The fixed (360, 24) click lands on the window close button, which closes the Obsidian window and the CDP target with it. At 1400 px the same point falls on the tab header, which is why wide runs pass.

Fix: target a computed safe point (for example the active leaf's view-content center or the workspace root's bounding box queried through Runtime.evaluate) or skip the synthetic click when the viewport is narrow, and add an offline test in scripts/test-obsidian-property-editor-e2e.cjs asserting the click never falls inside `.titlebar-button-container` / `.mod-close` bounds for 390 and 1400 widths. Then remove the 1400-restore ordering workaround's dependence, or keep it only as layout hygiene.


Narrow-viewport reopen silently kills the real-Obsidian property-editor acceptance run; today it only passes because of an ordering workaround.

## References

- file:explicit:62ca3f23086f9033d49ae4ef

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-pv: Property-editor e2e focus click at (360,24) hits Obsidian's window close button at 390px [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-pf.5.1.land][1] | Confirm new follow-up task state after link/update | 1 |
| read-by | [agent:bob-cli-pl.6.1.land][2] | Check whether this property-editor e2e defect is caused by or relates to epic bob-cli-pl.6.1 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.5.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pl.6.1.land/README.md

<!-- sase:referenced-by:end -->
