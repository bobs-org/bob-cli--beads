# Bead: bob-cli-rr — Walker footer clips off the window's left edge at narrow widths: freshnessFooterFit measures only its own item, not the status bar

[Bead Pages](../README.md) / bob-cli-rr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ra.land` · **Size:** medium
**Created:** 2026-11-28 07:28:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-p5][1] | Same right-anchored status bar: the selector x shifts with panel width; a stable panel slot or width budget could fix both |
| related | [bead:bob-cli-qq.10.3][2] | Fixed narrow clipping of the cabinet pick overlay in the same footer at 420 px; reuse its shed and measure approach |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-p5/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qq/bob-cli-qq.10.3.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ra.5 (note #4, PROPOSED FOLLOW-UP) and triaged by the bob-cli-ra land agent.

\## What is wrong

In a 420 px Obsidian window, the walker footer's status-bar content is cut off at the window's left edge. In the bob-cli-ra.5 acceptance captures (project, notebook, and prose notes, `n` family selected), the `[[ s w n b ]]` selector and the start of the links panel are cut. In `project-live-light-420.png` only part of the `s` letter shows, and the panel reads `⇄ Links · foo 2/3 open ⏮ pig ‹ bar bop › goo ⏭ · ]} goo`. The panel never sheds its hint, group arms, or context, because the fitter never sees an overflow.

\## Root cause (confirmed by reading the code)

`freshnessFooterFit(el, parts, view)` in `plugins/bob-ledger-tools/src/121-freshness-footer-paint.js` (~line 484) sheds slots end-first in a loop guarded by `overflows()`, which returns only `el.scrollWidth > el.clientWidth + 1` (~line 604). The footer item is a flex child of Obsidian's right-anchored `.status-bar` and is not width-constrained, so its own `clientWidth` grows with its content and `overflows()` stays false. When the status bar as a whole is wider than the window, its left side overflows off-screen. All walker footers share this code (`s` review, `w` lane, `n` links, `b` bank), so the bug predates bob-cli-ra. The link-walk epic only made the `n` panel fuller on tree notes.

\## Fix direction

Measure the space actually available to the footer item: for example, the status bar's `clientWidth` minus its siblings' widths, or the item's bounding rect against the status bar or window left edge. Feed that into the shed loop so slots shed end-first until the whole bar fits. Keep the shed order and calm states documented in `glossary:walker-footer` ("sheds end-first as the bar narrows"). Prove the fix in real Obsidian at 420 px for all four families (`scripts/obsidian-walker-footer-e2e.cjs` and `scripts/obsidian-tree-walk-e2e.cjs` both capture the status bar), and add a unit vector in which the parent bar overflows but the item does not.

Evidence: ra.5 screenshots `file:explicit:78352ade714018b409dcdcac` (run1/run2 `*-420.png`) and review `file:explicit:a1ed81b79efe17d52d0bc55e` ("Observations outside the rail").

---

\## Bug

- **Location:** `plugins/bob-ledger-tools/src/121-freshness-footer-paint.js freshnessFooterFit`

Open a project, notebook, or prose note with the `n` bracket family selected in a 420 px-wide Obsidian window (the bob-cli-ra.5 tree-walk runner does this: `xvfb-run -a node scripts/obsidian-tree-walk-e2e.cjs` with the 420 px capture). The status bar's left side (the `[[ s w n b ]]` selector and the start of the Links panel) falls off the window's left edge, and no panel slot sheds.


At narrow widths (split panes, small laptop windows), every walker footer can lose its selector and leading context off-screen instead of shedding gracefully. That defeats the end-first shed contract, and the tree-note links panel is the most visible case.

## References

- file:explicit:78352ade714018b409dcdcac
- file:explicit:a1ed81b79efe17d52d0bc55e

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rr: Walker footer clips off the window's left edge at narrow widths: freshnessFooterFit measures only its own item, not the status bar [ready]"]
```
