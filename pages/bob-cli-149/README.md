# Bead: bob-cli-149 — Reading view draws the SASE recipe brackets twice on a bulleted recipe

[Bead Pages](../README.md) / bob-cli-149

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.land/README.md) · **Size:** large
**Created:** 2026-12-23 04:20:06 EST

## Description

Proposed by `bob-cli-13p.4` (note #2), from a scratch vault in real Obsidian. The phase did not
change this code and did not check the base build. The land agent has not reproduced it.

In Reading view, a task's bulleted `sase` recipe shows the recipe brackets twice: once as the
row's bullet, painted by Bob Ledger Tools (task anatomy), and once in the header of the Bob SASE
card. One of the two should stand down when both plugins are on.

---

\## Bug

- **Location:** `bob-plugins: bob-ledger-tools task anatomy marks (Reading view) and bob-sase src/069-card.js`

With Bob Ledger Tools and Bob SASE on, open a task with a bulleted `sase` recipe in Reading view. The brackets show as the row bullet and again in the card header.

Cosmetic: a doubled mark on every recipe in Reading view.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-149: Reading view draws the SASE recipe brackets twice on a bulleted recipe [open]"]
```
