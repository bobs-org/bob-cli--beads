# Bead: bob-cli-ed — Record the prose-tables-print-as-records decision for bob ref create PDFs

[Bead Pages](../README.md) / bob-cli-ed

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-eb.land` · **Size:** small
**Created:** 2026-10-30 02:31:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-eb][1] | Epic whose prose-table records layout this decisions strand records; all six phases proposed it |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-eb/README.md

<!-- sase:links:end -->

## Description

Every bob-cli-eb phase (bob-cli-eb.1 through bob-cli-eb.6) recorded the same PROPOSED FOLLOW-UP: record a decisions strand stating that prose tables in `bob ref create` PDFs print as single-column records. The epic's auto decision `decision_record = no` (no human reviewed the plan) forbade editing memory in-epic, so the land agent for bob-cli-eb filed this task for Bryan to approve or cancel. Wait for bob-cli-eb to close: its landing tale changes record spacing and adds a run-in lead-in to meet the per-document page limit, and the strand should describe the settled behavior.

---

\## Memory update

- **Path:** `decisions/prose-tables-print-as-records.md`

Add a new `decisions` strand `prose-tables-print-as-records` in the web's existing record format, after epic bob-cli-eb (Highlight-friendly table layout for bob ref create PDFs) closes so it records the settled layout:

- **Applies to:** `bob ref create` pandoc renders (Markdown, `-M`, note snapshots) and web-clip print renders.
- **Claim:** tables whose body cells hold prose (a column-2+ body cell with at least `highlights.table_prose_words` words, default 12) print as single-column row records; other tables, and every complex table, stay grids. Reversible per table (`bob-records`/`bob-grid` Div), per document (frontmatter `bob-tables`), and globally (`highlights.table_layout`). Existing PDFs are never re-rendered.
- **Why:** macOS 26 PDFKit visually detects tables and takes over drags inside them (whole-cell `isTableCellSelection` or nil), so Highlights saves zero-QuadPoint annotations; no restyled grid escaped detection in the Mac probe, while row records kept normal selection.
- **Cost:** prose comparison tables lose side-by-side scanning, and Highlights' image-selection table-to-CSV export stops working on records.
- **Reopens when:** a macOS PDFKit change stops table-drag takeover (then flip `highlights.table_layout: grid`).
- **Evidence:** research `202610/ref_create_table_layout_for_highlights/ref_create_table_layout_for_highlights.md`, the acceptance report `202610/ref_create_table_layout_for_highlights/acceptance.md`, and the bob-cli-eb commits (b47617dc, 7d765b80, 66bdd211, a984ec57, a3735b91, plus the landing tale's page-budget fix).

Use `/sase_memory_write`, then `sase memory init`, `just docs-gen` (regenerates `docs/develop/decisions.md`), and `just docs-check`. Needs Bryan's approval: the epic's auto decision `decision_record = no` declined this in-epic because no human reviewed the plan.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ed: Record the prose-tables-print-as-records decision for bob ref create PDFs [ready]"]
```

## Dependencies

- **Depends on:** [bob-cli-eb](../bob-cli-eb/README.md) ✓ · ⧖ 2026-10-29

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-eg.2--1][1] | Need whether prose-tables-as-records already tracks this snapshot test failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-eg.2.md

<!-- sase:referenced-by:end -->
