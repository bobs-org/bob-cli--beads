# Bead: bob-cli-jw — bob periods show: optional root\_hue\_collision warning when charted top roots share one hue

[Bead Pages](../README.md) / bob-cli-jw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-js.land` · **Size:** medium
**Created:** 2026-11-10 15:16:57 EST

## Description

Proposed by bob-cli-js.5 note #2 (PROPOSED FOLLOW-UP), which plan:202611/period_strip_two_charts.md (phase long_periods, step 10b) asked for. Triaged by the bob-cli-js land agent.

The period Roots chart colors its displayed `root` series by identity. `statsPanelDistinctHues` in bob-plugins `src/239-plugin-stats-panel-models.js` lets each root claim its reported `homes[key].hue` in label-then-key order, and a root that loses its preferred hue moves to the next free palette hue. That shift is silent, so the user cannot tell that a root is wearing a hue that isn't its own.

Concrete case on Bryan's vault: with a workspace build of bob-cli 947f24ff, `bob periods show 2026-W45 -f json` charts the top roots bob, gtd, sase, dev, and love. `homes` reports both `bob.md` and `dev.md` with `hue: "blue"` (`hue_source: "color"`), so dev is repainted in another hue in that week's strip but stays blue elsewhere.

Proposal: add an optional, never-failing `root_hue_collision` entry to the `bob periods show` `warnings[]`, using the existing `StatsWarning` shape (`code`, `message`). Emit it when two or more of the displayed `kind: "root"` series in `charts.roots` (src/native/periods/charts.rs) share one non-null reported hue. The message names the roots, the shared hue, and the fix (`color:` frontmatter on one of them). Muted roots and `@` buckets never count. Decide whether a pin should be required on both roots for the warning to stay quiet. Document the warning in docs/periods.md and add unit plus CLI tests. The plugin needs no change unless it chooses to surface period warnings.

---

\## Feature proposal

Proposed by bob-cli-js.5 note #2 (PROPOSED FOLLOW-UP), which plan:202611/period_strip_two_charts.md (phase long_periods, step 10b) asked for. Triaged by the bob-cli-js land agent.

The period Roots chart colors its displayed `root` series by identity. `statsPanelDistinctHues` in bob-plugins `src/239-plugin-stats-panel-models.js` lets each root claim its reported `homes[key].hue` in label-then-key order, and a root that loses its preferred hue moves to the next free palette hue. That shift is silent, so the user cannot tell that a root is wearing a hue that isn't its own.

Concrete case on Bryan's vault: with a workspace build of bob-cli 947f24ff, `bob periods show 2026-W45 -f json` charts the top roots bob, gtd, sase, dev, and love. `homes` reports both `bob.md` and `dev.md` with `hue: "blue"` (`hue_source: "color"`), so dev is repainted in another hue in that week's strip but stays blue elsewhere.

Proposal: add an optional, never-failing `root_hue_collision` entry to the `bob periods show` `warnings[]`, using the existing `StatsWarning` shape (`code`, `message`). Emit it when two or more of the displayed `kind: "root"` series in `charts.roots` (src/native/periods/charts.rs) share one non-null reported hue. The message names the roots, the shared hue, and the fix (`color:` frontmatter on one of them). Muted roots and `@` buckets never count. Decide whether a pin should be required on both roots for the warning to stay quiet. Document the warning in docs/periods.md and add unit plus CLI tests. The plugin needs no change unless it chooses to surface period warnings.


The plan marked this warning optional and assigned it to a follow-up rather than to any bob-cli-js phase. The epic's identity color rule already keeps colors deterministic, so the warning is a diagnostic improvement, not missing epic behavior.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jw: bob periods show: optional root_hue_collision warning when charted top roots share one hue [ready]"]
```
