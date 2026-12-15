# Bead: bob-cli-c8 — Day strip legend items overlap each other when root labels are long

[Bead Pages](../README.md) / bob-cli-c8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.145.w6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.145.w6.md) · **Size:** small
**Created:** 2026-10-25 13:04:35 EDT · **Closed:** 2026-10-26 09:56:18 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-c6][1] | Same Day strip surface (bob-ledger-tools day-strip fragments); independent defect, but both touch the strip and its docs |
| related | [bead:bob-cli-cg][2] | Same stat-row redesign era; that fix also edits the Day strip preview harness checks |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-c6/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cg/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/styles.css .bob-day-strip-legend-item (min-width: 0) and scripts/preview-day-strip.template.html legend overlap check`

In bob-plugins, render the Day strip preview matrix:

\```sh
npm run build
node scripts/preview-day-strip.cjs --out /tmp/bob-day-strip-preview
\```

Open `day-strip-540-dark.png` (or 700/410) and find the **Long labels** cell
(fixture `longLabels`, roots such as `job_2026_apply_29 long root` and
`Long Systems Research 1`). The legend row reads as overlapping text —
`job_2026_apply_29 lo…` paints over `Long Systems Research…`, which paints over
`Long Personal Develo…` and the values `25m` / `102m` — while the matrix still
reports `pass` with legend overlap 0px. Seen on bob-plugins origin/master
a61d907 and on the redesign prototype alike.

Root cause (high confidence): `.bob-day-strip-legend-item` is an
`inline-flex` item with `min-width: 0` inside the `overflow: hidden`
`.bob-day-strip-legend` flex row, so long items shrink below their content
width but their text stays `overflow: visible` and paints over the next item.
The harness's legend checks compare the shrunken item boxes (and label
truncation) rather than each item's `scrollWidth` against its box, so they
cannot see it.


Any day whose top roots have long labels (long project file stems are common,
e.g. `job_2026_apply_29`) gets an unreadable legend line in the Day strip on
every daily note; the docs promise legend labels never ellipsize and that the
narrow counter hides extras, but nothing protects the wide layout. Fix by
letting items keep their content width (`flex: none`) and dropping trailing
items into the `+N` counter, or by clipping each item, and add a harness check
that compares each visible legend item's `scrollWidth` with its box.

## Notes

[2026-10-26T13:56:18Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.land] Resolved on bob-plugins master by 41f2093 (concurrent agent 14i: flex:none legend items plus a measured fit pass that drops lowest-minute roots into one +N counter whose title lists them, with a names-only fallback) and batch-12 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.5 commit abb6ea6, which added the item-level legendItemOverflow check (scrollWidth vs box) to the preview harness. The phase showed the check fails on the old min-width:0 CSS for longLabels at 410/540/700 light+dark (26-127 px) and passes with the fix (114 cells, 0 failures). docs/stats.md (bob-cli 69dfd7e8) documents the fit/+N behavior. Lander verified the vault bob-ledger-tools 1.73.0 main.js and styles.css are byte-identical to master.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-c8: Day strip legend items overlap each other when root labels are long [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.5][1] | Need task details for legend overflow defect | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][2] | Batch-12 candidate ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md

<!-- sase:referenced-by:end -->
