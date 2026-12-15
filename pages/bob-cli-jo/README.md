# Bead: bob-cli-jo — Notebook migration wave 2

[Bead Pages](../README.md) / bob-cli-jo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-j8.10` · **Size:** large
**Created:** 2026-11-10 08:14:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-j8][1] | wave-2 census filed by notebooks wrapup so it survives after the epic lands |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j8/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Migrate the remaining vault notes that the notebooks epic left for a second wave,
after Bryan decides a home for each cohort. Wave 1 (bob-cli-j8.9) retyped the
26-file manifest only. This bead carries the census and the decisions that still
need a human answer; it does not migrate anything until those answers exist.

Cohorts (from `plan:202611/bob_notebooks.md` notebooks-wrapup, binding over
`research:202611/bob_notebooks/bob_notebooks.md` § Wave 2):

- `work` and `work_ideas` (211 bullets). Do not quietly parent `work_ideas` to
  `job` or `dev`; decide what `work` is first (area, archive, or something else).
- Google-era meeting notes and `*_cls` notes: archive, or notebooks under `job`.
- Zorg design history: under `bob`?
- `people`, `shortcuts` (strip its `# ----- TABLE -----` pseudo-H1), `define`,
  and `remarkable`.
- `the_monthly` (triage its checkboxes; dropped from wave 1 because 5 checkbox
  lines and 3 zorg open-task lines would fail `check`) and
  `sase_blog_0_legacy_notes` (no bullets, one numbered list, calls itself
  obsolete).
- The `eat` hub (coordinate with record notes).
- `tick::` children in the idea queues (`dev_ideas`, `gtd_ideas`, and `ideas`).
  Converting the parent to a notebook is safe; those fields do nothing today.
  Triage the inert children into real tasks or delete them.

Do not rename files. Keep block IDs and zorg provenance. Reuse wave 1's
frontmatter-only edit (type, quoted parent, summary, H1 when missing). Skip any
row that still has checkbox lines or an area/project/ref/record child.

Success once a cohort is chosen: `bob notebooks check` reports zero errors on
the new notebooks, each appears in exactly one root catalog, block-ID sets and
vault-wide `#task` counts are unchanged, and a second `bob notebooks sync` is a
no-op.

\## Why this is out of scope for bob-cli-j8

Epic bob-cli-j8 implements the notebook type, capture, catalogs, plugins, Mac
presentation, and the wave-1 manifest. Wave 2 is a later vault migration that
depends on Bryan's home decisions, not on more product code. Filing it here
keeps the census after the epic's land agent closes bob-cli-j8.

---

\## Feature proposal

Migrate the remaining vault notes that wave 1 left behind, after Bryan decides a home for each cohort: work/work_ideas, Google-era meeting and *_cls notes, zorg design history, people/shortcuts/define/remarkable, the_monthly and sase_blog_0_legacy_notes, the eat hub, and tick:: children in the idea queues.


Epic bob-cli-j8 implements the notebook type and the wave-1 26-file manifest only. Wave 2 is a later vault migration that needs Bryan's home decisions, not more product code.

## Notes

[2026-11-17T16:12:47Z · 1dh] 2026-11-17 triage: one wave-2 group is partly done (eat.md is now an album, legacy_eat.md a notebook). work/work_ideas, people, shortcuts, define, remarkable, the_monthly, sase_blog_0_legacy_notes, and ideas still have no notebook type; the census may need trimming.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jo: Notebook migration wave 2 [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-j8.10][1] | Confirm wave-2 migration task bead exists before wrapup close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j8.10/README.md

<!-- sase:referenced-by:end -->
