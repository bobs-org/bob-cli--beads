# Bead: bob-cli-y2 — Prose Card 'N to write' chip paints as a cramped default button in the stock theme

[Bead Pages](../README.md) / bob-cli-y2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-xs.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md) · **Size:** small
**Created:** 2026-12-14 09:42:33 EST

## Description

Proposed by bob-cli-xs.7 (note #3, PROPOSED FOLLOW-UP) and triaged by the bob-cli-xs land agent. It predates the epic (same on bob-plugins f3be246d).

On the Prose Card's measures row, the `N to write` chip is meant to read as quiet text with a dashed underline. In the stock Obsidian theme it paints as a default button instead: a filled box with its text touching the edges.

Root cause, from the source: `.bob-prose-note-card-unwritten` in plugins/bob-ledger-tools/styles.css resets padding, border, and background, but Obsidian's own `button:not(.clickable-icon)` rule is more specific, so its background and box shadow win while our `padding: 0` stays. The reset also never clears `box-shadow` or `height`. Raise the selector's specificity and clear those two as well. Check that the Beats pill beside it, and the other text-like buttons on property cards, are not affected the same way.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/styles.css .bob-prose-note-card-unwritten`

Open a prose note with at least one stub section in Obsidian's default theme (seen in a scratch vault, light theme) and look at the measures row under the title. Not yet checked in Bryan's live theme.


Cosmetic: a boxed chip with text against its edges on every prose note with stub sections.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y2: Prose Card 'N to write' chip paints as a cramped default button in the stock theme [ready]"]
```
