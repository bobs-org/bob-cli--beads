# Bead: bob-cli-cg — docs/stats.md Day strip height budget (56/80 px) is stale; the preview harness enforces 84/136 px

[Bead Pages](../README.md) / bob-cli-cg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.5d.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5d.cld/README.md) · **Size:** xsmall
**Created:** 2026-10-26 11:59:01 EDT · **Closed:** 2026-10-26 12:46:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-c8][1] | Same stat-row redesign era; that fix also edits the Day strip preview harness checks |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-c8/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `docs/stats.md:981-983 (### Day strip, Layout paragraph)`

1. `sed -n 978,984p docs/stats.md` (### Day strip, Layout paragraph) reads: "Height budget at a 16 px base: at most 56 px when the facts fit on one line (540 and 700 px), at most 80 px when they wrap once (410 px)." `git log -S "at most 56 px" -- docs/stats.md` shows it came from 24fcc300 (2026-10-25), written for the earlier inline LABEL-value layout.
2. In bob-plugins, `scripts/preview-day-strip.cjs:225` enforces `item.factRows <= 1 ? 84 : 136` and its matrix-report sentence says "≤84 px when the facts fit on one row, ≤136 px when they fold to two rows". These budgets landed with the stacked stat-row redesign (bob-plugins 04c61c7, 2026-10-25), whose plan updated the harness but not the docs numbers.
3. Rendering the production `main.js` + `styles.css` (bob-plugins 43a04d6) in headless Chrome at a 16 px base measures today's strip at 81.1 px on one row (540/700 px) and 131.6 px folded (410 px) — over the documented 56/80 px, within the enforced 84/136 px.

Fix: change the docs/stats.md sentence to 84 px / 136 px (and "fold to two rows"), then `just docs-check`. If the typical-day rail from research:202610/day_strip_typical_day_comparison__cld.md is adopted, its docs phase raises these to 94/156 px instead.


Docs contract misstates the strip's height budget by 28-56 px; agents changing the strip may wrongly treat the shipped 81/132 px strip as over budget or tune against the wrong numbers. Low severity, docs only.

## Notes

[2026-10-26T16:46:33Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land] Resolved by agent 14l's Day strip theme lane, verified by the batch-13 lander's no-limit backlog audit. docs/stats.md:1012-1013 (bob-cli 5e8c6ecd) now says at most 116 px on one line and 167 px wrapped. bob-plugins scripts/preview-day-strip.cjs:14-15 (457db03) enforces DAY_STRIP_HEIGHT_ONE_LINE = 116 and DAY_STRIP_HEIGHT_WRAPPED = 167 through the same constants at :228. Docs and harness agree again, and the 56/80 px wording is gone.

## References

- research:202610/day\_strip\_typical\_day\_comparison\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cg: docs/stats.md Day strip height budget (56/80 px) is stale; the preview harness enforces 84/136 px [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][1] | Check whether 14l's docs update resolved it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
