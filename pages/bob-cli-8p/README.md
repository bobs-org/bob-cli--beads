# Bead: bob-cli-8p — Record the decision that Highlights-bound PDFs render on pandoc + xelatex with the text-layer rule

[Bead Pages](../README.md) / bob-cli-8p

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-87.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-87.land.md) · **Size:** small
**Created:** 2026-10-17 10:04:41 EDT · **Closed:** 2026-11-27 10:08:54 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-90][1] | Related PDF rendering context; different scope, see task description |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-90/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/annotated-pdfs-render-on-xelatex.md`

Proposed by bob-cli-87.12 note #19 (bob-cli-87 land agent triage). Add a decisions-web strand, working name `annotated-pdfs-render-on-xelatex`, via /sase_memory_write and then run `sase memory init`:

- Claim: Highlights-bound PDFs that bob renders, both note snapshots (`bob ref create <vault note>`) and research-report Markdown, use pandoc + xelatex with the text-layer rule (ragged-right, no hyphenation, `Ligatures=NoCommon`, zero Type 3 body fonts) and never Chromium/Skia with variable fonts. Note snapshots are dated reading projections, not prints.
- Why: the PDFKit and real-quote measurements in research:202610/area_project_note_reading_pdfs (Chromium Type 3 variable-font embedding damaged 2.4-6.4% of PDFKit words; xelatex read back clean), plus the 2026-10-17 Mac PDFKit corpus probe (101/101 snapshots, 0 unexplained words).
- Rejected alternatives: Chromium; Typst now (recorded runner-up for a future engine-wide migration); Lua-side Bob parsing (Rust owns the semantics).
- Reopens when: the TeX long tail keeps tripping the corpus gate; bulk or automated snapshots; color emoji.
- Evidence: plan:202610/note_snapshots.md and the bob-cli-87 commits.

The bob-cli-87 plan explicitly kept this out of that epic (decision_record = no), so closing this task still needs Bryan's explicit approval of the memory edit.

## Notes

[2026-10-20T21:40:14Z · bob-cli-a0.land] Follow-on from bob-cli-a0.land (bob-cli-a0 notes #1/#2): commit 1513a385 ended docs/highlights-create.md:116 at '...damages some extracted words.' with no citation, because the private research link could not be published. Once this decision record is accepted, run just docs-gen and link that sentence to the generated /develop/decisions/#<slug> anchor on the public docs site.

[2026-11-27T15:08:54Z · 1h4] Triage 2026-11-27: bob-cli-87's DECISIONS note records 'Reviewer decisions (final, reviewer via ACE): decision_record = no' for the xelatex/never-Chromium record. A human-declined memory decision files nothing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8p: Record the decision that Highlights-bound PDFs render on pandoc + xelatex with the text-layer rule [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
