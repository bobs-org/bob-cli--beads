# Bead: bob-cli-uy — Gaps ghost rows use an illegal CodeMirror block widget from a ViewPlugin

[Bead Pages](../README.md) / bob-cli-uy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md) · **Size:** medium
**Created:** 2026-12-06 12:34:37 EST · **Closed:** 2026-12-07 08:03:29 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-s9.19.7.5][1] | Upcoming Gaps performance work shares this renderer; acceptance remainder must first make ghost decorations legal |
| related | [bead:bob-cli-tl][2] | Same Gaps painter, distinct defect: invalid block-decoration ownership versus caret/cache refresh |
| related | file:explicit:955735984125e8b859ded48d | attached via sase artifact create --bead |
| related | file:explicit:b4793c874c2df9d679cf1c7a | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.19.7.5.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tl/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.19.7.3.1.3 note #4; evidence file:explicit:5f87d4995359d549157b6179. On bob-plugins dcfbc0da, src/278e-plugin-gap-section-paint.js line 728 still creates Decoration.widget({widget, side:1, block:true}) while lines 269-270 supply decorations from RowPaintPluginClass through ViewPlugin. Installed CodeMirror view rejects this at dist/index.cjs:2845. Introduced by da3fc66b (closed Gap Notes epic bob-cli-t2); f2618176 made the stale cache supply ghosts. This differs from closed bob-cli-tl (selection/caret refresh); active s9.19.7.5 concerns performance and did not cause it. Repair the decoration ownership with a StateField/direct decoration provider, or another legal equivalent that preserves row layout, clicks, live updates, and source neutrality. Add real CodeMirror/Obsidian coverage with visible ghost rows. A one-property scratch workaround allowed the gesture probe, but has not shipped. Size medium: root cause is known and bounded to one renderer plus its tests. The burst landing remainder will integrate this fix to run acceptance on real candidate bytes.

---

\## Bug

- **Location:** `plugins/bob-ledger-tools/src/278e-plugin-gap-section-paint.js createGapSectionPaintExtension/buildGapSectionDecorations`

On 189250b9, obsidian-perf.cjs --scenario all-enabled --runs 1 --warmups 0 --fixture-date 2026-12-03 fails 2/2 at walk steady-state setup: RangeError: Block decorations may not be specified via plugins. The unchanged illegal decoration remains at dcfbc0da; removing block:true in a probe completes the run.

Live Preview daily notes with unnoted gaps can crash rendering; the actual burst candidate cannot complete its required gesture check.

## Notes

[2026-12-07T13:03:29Z · bob-cli-s9.19.7.3.1.land] Fixed by bob-plugins 2c386ec2 (epic bob-cli-s9.19.7.3.1 remainder): src/278e-plugin-gap-section-paint.js now supplies Gaps ghost rows from a StateField (gapSectionCreateGhostStateField, EditorView.decorations.from) registered beside the inline row-paint ViewPlugin, which no longer emits any block decoration; recompute on doc change, the snooze-marks refresh effect, and Live Preview/editor-info field changes; click still routes to gapSectionOpenGhost and writes nothing. Unchanged through master 2138f159 (fragment byte-identical to measured candidate 8ec424f1). Verification by the bob-cli-s9.19.7.3.1 land agent on 2026-12-07: unit test-ledger-tools-gap-section 21/21; the real-Obsidian regression in scripts/obsidian-editor-viewport-e2e.cjs passes end to end on 2138f159 with BOB_BIN (27 rebuild comparisons, 0 unsupported shim calls) for fixture today 2026-12-07 and 2026-12-03: ghost row for pin 0930 rendered visibly below its source row, click callback received date+pin, source bytes unchanged, 0 RangeError (reports file:explicit:b4793c874c2df9d679cf1c7a, file:explicit:955735984125e8b859ded48d). The lander fixed a date-dependent seed bug in that e2e (seeding today's default stats key redirected the day to a range key, so the ghost never painted) and documented BOB_BIN in docs/develop/validation.md. Actual-candidate gesture run on 8ec424f1 completed with no RangeError (file:explicit:eacc826b1f80ff0f6c6abbb2, file:explicit:277f29ddac084f9a868ccbc2), versus 2/2 crashes on 189250b9 (file:explicit:5f87d4995359d549157b6179). Related bob-cli-tl (caret/cache) and bob-cli-s9.19.7.5 (perf) remain distinct.

## References

- file:explicit:5f87d4995359d549157b6179

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uy: Gaps ghost rows use an illegal CodeMirror block widget from a ViewPlugin [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][1] | Need status and latest notes for epic landing reconfirmation | 2 |
| read-by | [agent:bob-cli-s9.19.7.5][2] | Related link: Gaps renderer bug sharing painter; check sequencing for memoization | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.5/README.md

<!-- sase:referenced-by:end -->
