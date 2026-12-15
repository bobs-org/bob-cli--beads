# Bead: bob-cli-9q — Mark CSS gates hide ◐ progress marks, 🔓 glyphs, and Tasks date marks in Obsidian popout windows

[Bead Pages](../README.md) / bob-cli-9q

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.11r](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.11r.md) · **Size:** small
**Created:** 2026-10-19 09:41:10 EDT · **Closed:** 2026-10-26 08:21:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cb][1] | Same main-window-only body-class root cause; 9q's batch-11 fix added the BobLedgerToolsMarkGateMixin this task should reuse |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cb/README.md

<!-- sase:links:end -->

## Description

Several bob-ledger-tools mark families gate visibility with a CSS rule keyed on a class that the
plugin adds only to the **main window's** `document.body`:

- `styles.css:1673` `body:not(.bob-progress-marks) .bob-progress-mark { display: none; }`
- `styles.css:1709` `body:not(.bob-unblocked-glyphs) .bob-unblocked-glyph { display: none; }`
- `styles.css:1322` `body:not(.bob-date-marks) .bob-date-mark[data-host="tasks"] { ... }`

The setup/toggle methods (`setupProgressMarks`, `setupUnblockedGlyph`, `setupDateMarks`, and their
`toggle*` twins in `src/266`, `src/268`, `src/271`) call `document.body.classList.add(...)` on the
main window only, and nothing in `src/*.js` listens for `workspace` `window-open` or touches a
popout's `win.doc.body` (grep for `window-open|activeDocument|.doc.body` finds nothing).

Obsidian injects plugin `styles.css` into popout windows, but a popout has its own `<body>`. Unless
Obsidian mirrors arbitrary plugin-added body classes into popouts (believed not to), every
`body:not(.bob-…)` gate matches there and hides the ◐ In Progress marks, the 🔓 unblocked glyphs,
and the Tasks-result date marks in any note opened in a popout window, even with the toggles on.

Found while designing Today marks (bob-ledger-tools), which avoid the pattern by gating on an
opt-out `body.bob-today-marks-off` class instead.

Suggested fix: invert each gate to an opt-out class (`body.bob-progress-marks-off …`) so the
default is visible everywhere, or mirror the toggle classes onto each popout body on
`workspace.on("window-open")` and on toggle.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/styles.css:1322,1673,1709 and setup/toggle methods in src/266, src/268, src/271`

Open today's daily note (with an In Progress Task Link under an open Pomodoro) in a popout window (right-click tab → Open in new window), confirm the ◐ mark shows in the main window but not in the popout; inspect the popout <body> classList for bob-progress-marks.

Read-time marks silently disappear in popout windows only; low severity unless Bryan uses popouts.

## Notes

[2026-10-26T12:21:59Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.land] Fixed in bob-plugins 4e54e2f (batch 11 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.3): new BobLedgerToolsMarkGateMixin (src/266-plugin-mark-gate-mirror.js) mirrors bob-date-marks, bob-progress-marks, and bob-unblocked-glyphs onto the main body, each markdown leaf's container document, and every window-open popout document, on setup and on every toggle. The opt-in CSS gates were kept so toggle-off still holds in popouts. Lander re-ran the date-marks, progress-marks, and unblocked-glyph suites on master 04c61c7 (41/23/20 pass, including the popout before/after-toggle tests) and confirmed the mixin is in the deployed vault bob-ledger-tools main.js. The four remaining body-class gates with the same root cause (priority, task-tag, fresh, today-off) are tracked in bob-cli-cb.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9q: Mark CSS gates hide ◐ progress marks, 🔓 glyphs, and Tasks date marks in Obsidian popout windows [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.3][1] | need bug details for popout marks | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][2] | Confirm close status | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.land][3] | Batch-11 phase scope and baseline for the successor epic plan | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-as.6][5] | Compare clean-base full-suite failures with existing reports before recording phase follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-as.6/README.md

<!-- sase:referenced-by:end -->
