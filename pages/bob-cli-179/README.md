# Bead: bob-cli-179 — Bob pickers show a second focus ring in the filter box and a tooltip over the list

[Bead Pages](../README.md) / bob-cli-179

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** medium
**Created:** 2026-12-25 19:26:17 EST

## Description

Proposed by bob-cli-16l.1.6 (notes #2 and #5); seen again in the e2e screenshots and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it. Seen only in Send task to…; that the others share it follows from the shared CSS and code, which are older.

Tooltip: Obsidian turns `aria-label` into a tooltip, and the shared picker puts `resultsLabel` on the list as an `aria-label`. `aria-labelledby` on a hidden element would name the list without one. Ring: `.bob-cnp-input:focus` sets `box-shadow: none`, but Obsidian's own rule for a focused text input is probably more specific; confirm in the inspector.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/styles.css (.bob-cnp-input) and the shared FilteredPickerModal`

On athena run `npm run test:e2e:send-task -- --out DIR` and open strip-wide-dark.png: a grey ring inside the purple box, and a “Places for this task” tooltip over the rows.

Cosmetic, on every Bob picker that filters a list.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-179: Bob pickers show a second focus ring in the filter box and a tooltip over the list [open]"]
```
