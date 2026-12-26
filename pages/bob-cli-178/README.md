# Bead: bob-cli-178 — Matched text in Bob pickers gets a 4px gap, and long names are cut without an ellipsis

[Bead Pages](../README.md) / bob-cli-178

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 19:26:05 EST

## Description

Proposed by bob-cli-16l.1.5 (note #4); checked in the CSS and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it.

Root cause: `.bob-cnp-row-title` in `plugins/bob-navigation-hotkeys/styles.css` is a flex row with `gap: var(--size-2-2)`, so each highlighted run becomes its own item, and `text-overflow` does nothing on a flex container. bob-cli-16l.1.5 set `display: block` for `.bob-cnp-send-row` only. Check rows that put an icon or chip inside the title before changing the shared rule.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/styles.css (.bob-cnp-row-title)`

Open a Bob picker other than Send task to…, such as the inbox route picker, and type `dev`. A row named dev_loop shows a gap after `dev`.

Harder to read names in most Bob pickers.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-178: Matched text in Bob pickers gets a 4px gap, and long names are cut without an ellipsis [open]"]
```
