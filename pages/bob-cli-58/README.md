# Bead: bob-cli-58 — bob ref create Markdown PDFs repeat the H1 as section 1 and double-number manually numbered headings

[Bead Pages](../README.md) / bob-cli-58

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.3x.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3x.cld/README.md) · **Size:** medium
**Created:** 2026-10-07 11:05:16 EDT · **Closed:** 2026-10-27 15:13:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-4u][1] | both touch the embedded Pandoc filter and flags in create.rs |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4u/README.md

<!-- sase:links:end -->

## Description

`bob ref create <report>.md` runs pandoc with `--toc --number-sections` and also passes the
first H1 as `--metadata title=...` (create.rs `render_temp_pdf`). Two layout defects follow
in most rendered research/chat PDFs:

1. **H1 rendered twice and every section under "1".** The H1 that became the title is still
   a level-1 section, so the title block shows the title and section 1 repeats it. Every real
   section is numbered `1.x` (TOC: `1 Auto-advancing…`, `1.1 Bottom line`, …). Documents with
   no H1 get `0.x` numbers instead (`0.1 Overview`).
2. **Double numbering.** Agent-written headings that carry their own numbers (`## 1. Evidence`)
   get pandoc's number too: TOC `1.2 1. Evidence`.

Measured on 2026-10-07 over the 291 PDFs in `~/bob/lib/chat` (pdftotext of the TOC pages):
239/291 have `1.1`-style sections; 147/291 show double numbering (for example
`acp_provider_design.pdf: 1.1 1. Bottom line`, `agent_catalog_pane.pdf: 1.2 1. Evidence`).

Possible fixes (choose in implementation): `--shift-heading-level-by=-1` when the document's
only H1 is its title (pandoc then promotes it to the title), and skip `--number-sections`
(or strip the manual prefix) when headings are already numbered. Keep heading ids stable:
GitHub-style anchors to numbered headings (`#1-evidence`) already fail to resolve under
pandoc's default ids. The backlinks research (research:202610/ref_create_pdf_backlinks__cld.md)
proposes aliasing those, so coordinate if both land.

---

\## Bug

- **Location:** `src/native/highlights_ref/create.rs render_temp_pdf (--number-sections, --metadata title, no --shift-heading-level-by)`

Render a report whose only H1 is its title and whose sections are '## 1. Summary', '## 2. Details': bob ref create report.md -o /tmp/r.pdf; pdftotext -l 1 -layout /tmp/r.pdf - shows the title twice and TOC lines '1.1 1. Summary', '1.2 2. Details'.

Every rendered research report Bryan reads in Highlights: 239/291 chat PDFs number all sections 1.x and repeat the title; 147/291 are double-numbered.

## Notes

[2026-10-07T15:05:37Z · research.3x.cld] Repro verified 2026-10-07 with the installed bob on athena: '# Report title' + '## 1. Summary' + '## 2. Details' rendered via 'bob ref create report.md -o r.pdf -n' gives TOC '1 Report title', '1.1 1. Summary', '1.2 2. Details', and the title appears in both the title block and section 1.

[2026-10-07T15:06:25Z · research.3x.cld] Related: bob-cli-4u (listen-card pandoc test) touches the same embedded pandoc filter/flags in create.rs. A typed artifact link could not be recorded: 'sase artifact link add' fails with 'artifact-link event store is invalid: operation_id de29d2e25c1cfb4381f223c44d576f8c was reused for different artifact link events'.

[2026-10-27T18:42:39Z · 14v] TRIAGE 2026-10-27: defect 1 is fixed. Commit 55334b09 (fix(ref): number Markdown sections from the top heading level) added the number_from_top_level Lua pass in src/native/highlights_ref/create.rs: a lone H1 now prints as an unnumbered, unlisted title heading and H2s number 1, 2, …; docs/highlights-create.md documents it. Defect 2 is still open: that pass never looks at heading text, so an agent heading like '## 1. Evidence' still gets pandoc's number too ('1 1. Evidence' after the shift). Remaining scope is the manual-number double numbering only.

[2026-10-27T19:13:54Z · bob-cli-d7.2] Defect 2 fixed: number_from_top_level Lua pass in src/native/highlights_ref/create.rs now detects self-numbered docs (any listed non-title heading with a manual number prefix: N./N) + space or dotted multi-level with optional trailing punctuation, matched on plain-text stringification; 2026-style bare years excluded) and adds unnumbered (never unlisted) to every heading, preserving ids/text/TOC/bookmarks and keeping code-catalog section labels consistent (null numbers). Covered by 5 new filter tests (self-numbered, mixed, year-led, lone-H1+numbered-H2s, unchanged) plus scratch renders: fixture TOC reads '1. Summary' not '1 1. Summary'; real agent report (file:explicit:ecae49b41bb5bae7bab2acc5) keeps pandoc numbering '1 Bottom line'. docs/highlights-create.md updated. just docs-check and just check pass.

[2026-10-27T20:23:20Z · bob-cli-d7.land] Prefix-boundary correction beyond d7.2: has_manual_number in src/native/highlights_ref/create.rs now requires whitespace after simple N./N) and validates dotted prefixes as complete integer components (^\d+(\.\d+)+$) with at most one trailing ./), rejecting bare 1./1), 2.3.. Topic, and 2..3 Topic. Those four leave Ordinary numbered (no starred sections); 1. Evidence, 10) Risks, 2.3 Details, 2.3. Details, 2.3) Details leave every heading unnumbered and listed with labels evidence/risks/details/details-1/details-2 and TOC entries; numbered lone H1 with ordinary H2s and unlisted numbered heading do not trigger doc-wide unnumbering. Three new tests beside section_numbering_self_numbered_doc_prints_author_numbers_only; 16/16 section-numbering tests pass; just lint passes; full cargo test --no-fail-fast passes (3759 lib + 2306 cli, 0 failed).

## References

- file:explicit:ecae49b41bb5bae7bab2acc5

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-58: bob ref create Markdown PDFs repeat the H1 as section 1 and double-number manually numbered headings [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6j--1][1] | finish approved plan implementation after verify passed | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:bob-cli-d7.2][3] | need defect details for d7.2 | 1 |
| read-by | [agent:research.0e.cdx][4] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][5] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.grk][6] | Need compact status of the ten highest-impact candidates before ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.6j.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-d7.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.grk/README.md

<!-- sase:referenced-by:end -->
