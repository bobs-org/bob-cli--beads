# Bead: bob-cli-sh — Walker-footer Chromium preview: stale n-create fixture lacks state: creatable, failing 12 contrast/dashed checks

[Bead Pages](../README.md) / bob-cli-sh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-sa.land` · **Size:** small
**Created:** 2026-11-30 20:30:09 EST

## Description

Proposed by bob-cli-sa.2 (note #1, PROPOSED FOLLOW-UP); reproduced and root-caused by the bob-cli-sa land agent.

\## What fails

`node scripts/preview-walker-footer.cjs --out <dir>` in bob-plugins (the Chromium walker-footer preview harness, not part of `npm test`) exits 1 with 12 failed checks, two per theme/width render (light/dark × 1100/700/460 px):

- `n-create next arm contrast is 2.12:1` (light) / `2.64:1` (dark)
- `n-create next arm is not a dashed creation target`

Observed at bob-plugins f488a4c8 (current master) and identically at 87f352b5~1, before any bob-cli-sa commit. After the bob-cli-sa lander fixed that epic's stale 420 px cabinet-overlay fixture, these 12 are the only preview failures.

\## Root cause

The `n-create` fixture in `scripts/preview-walker-footer.template.html` (~line 252) builds `ledger.linksWalkerFooterView({ next: { ..., exists: false } })` with no `state`. Production `plugins/bob-ledger-tools/src/124-links-walker-footer.js` (lines ~166 and ~209) now marks an arm create-eligible only when `link.state === "creatable"` (added in 7b44b29d / 5b34a69c). Without that state the arm renders as a ghost/unavailable arm: muted ink and no `bob-freshness-link-create` class, so the harness's contrast and dashed checks fail. The fixture is stale; production is consistent with the current state model.

\## Fix

Give the `n-create` fixture's `next` link `state: "creatable"` (and any other fields the current `linksWalkerFooterView` expects for a creatable arm), rerun the preview, and confirm 0 failed checks in light and dark at all three widths. If the creatable arm's ink still fails AA contrast, fix the `.bob-freshness-link-create` CSS rather than the check. Run `bob plugins sync` only if plugin source or CSS changes.

---

\## CI failure

- **Node:** `scripts/preview-walker-footer.cjs::n-create next arm (contrast + dashed create target)`

Deterministic: 12/12 identical failures on every run at f488a4c8 and at pre-epic 87f352b5~1, and the root cause is a fixture missing the link state that production now requires (link.state === "creatable" in 124-links-walker-footer.js).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sh: Walker-footer Chromium preview: stale n-create fixture lacks state: creatable, failing 12 contrast/dashed checks [ready]"]
```
