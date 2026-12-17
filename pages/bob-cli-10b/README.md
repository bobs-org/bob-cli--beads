# Bead: bob-cli-10b — bob-navigation-hotkeys bundle exceeds its checked-in ceiling since the Task Card Tags stage UI

[Bead Pages](../README.md) / bob-cli-10b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-104.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.land/README.md) · **Size:** small
**Created:** 2026-12-16 19:31:36 EST

## Description

Proposed by bob-cli-104.9 (note #1, PROPOSED FOLLOW-UP); triaged by the bob-cli-104 land agent. Not caused by bob-cli-104.

`scripts/test-plugin-bundle-budgets.cjs` "plugin bundles fit their checked-in ceilings" fails on bob-plugins master 104d39dd:
`[bob-navigation-hotkeys] 6030132 bytes exceeds ceiling 6007435 bytes by 22697 bytes`.

Root cause: `plugins/bob-navigation-hotkeys/main.js` crossed the checked-in ceiling in `scripts/plugin-bundle-budgets.json` (bytes baseline 5721366, ceiling 6007435, last reviewed 3b532cd4 on 2026-12-15). Bundle size by commit: e98c3931 5,994,117 (under) → cb4c3d13 6,028,012 (over; bob-cli-106.7 Task Card Tags row, key, stage UI, +33,895 bytes) → a46941fc 6,028,681 → 62d37d52 6,030,022 → 936cd946 6,030,064 → 104d39dd 6,030,132. bob-cli-106 is closed.

Fix: per the test header, ceilings change only by deliberate review. Either trim bob-navigation-hotkeys back under 6,007,435 bytes, or review the growth and commit a new bytes/sha baseline and ceiling for bob-navigation-hotkeys in scripts/plugin-bundle-budgets.json with the rationale in the commit message. Then run `npm run build:check` and `npm test`.

---

\## CI failure

- **Node:** `scripts/test-plugin-bundle-budgets.cjs::plugin bundles fit their checked-in ceilings`

Deterministic byte-size comparison of the committed main.js against a fixed JSON ceiling; failed identically in three consecutive npm test runs on 104d39dd and on clean 44161457 (bob-cli-104.9).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10b: bob-navigation-hotkeys bundle exceeds its checked-in ceiling since the Task Card Tags stage UI [open]"]
```
