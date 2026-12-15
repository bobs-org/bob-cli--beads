# Bead: bob-cli-wn — bob ref create refuses local PDFs with a damaged xref table or trailer that pdfinfo and mutool read

[Bead Pages](../README.md) / bob-cli-wn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.land.md) · **Size:** medium
**Created:** 2026-12-10 13:02:45 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wo][1] | Same local-PDF create path; the slow large-PDF dry run was measured on the mutool-repaired copy of the PDF this task cannot load |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wo/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-wa.9 (verify phase, note #4) and triaged by the bob-cli-wa land agent.

`bob ref create <local.pdf>` refuses any local PDF whose cross-reference table or trailer is damaged, on every route (`-t books`, `-t papers`, with or without `-W`):

    read PDF …: couldn't parse input: invalid file trailer

Observed on the original "Designing Data-Intensive Applications" PDF under `~/Sync/var/books/`. Poppler's `pdfinfo` reads the same file, and `mutool clean` repairs it into a copy that bob then accepts. The refusal comes from the strict `lopdf` load in the local-PDF path, before any books-specific code runs, so it is not caused by the books epic.

Root cause: bob loads local PDFs only through `lopdf::Document::load*`, which has no xref-recovery path. Candidate remedy: when the strict load fails with a trailer/xref parse error, retry through a repair (for example `mutool clean` or `qpdf --qdf` into a temp file, or lopdf's own reconstruct option if the pinned version has one), keep the original bytes untouched in the vault, and report the repair as a warning. Refuse as today only when the repair also fails.

---

\## Bug

- **Location:** `src/native/highlights_ref (local PDF load via lopdf::Document::load)`

Take any PDF and truncate or corrupt its trailer (for example, strip the final `startxref`/`%%EOF` block), confirm `pdfinfo damaged.pdf` still reads it, then run `bob ref create damaged.pdf -t papers -d`: it exits non-zero with `couldn't parse input: invalid file trailer`. `mutool clean damaged.pdf fixed.pdf && bob ref create fixed.pdf -t papers -d` succeeds.


Any real-world PDF with a damaged xref (common in scanned or re-saved books) cannot be filed at all; the only workaround is a manual mutool clean.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wn: bob ref create refuses local PDFs with a damaged xref table or trailer that pdfinfo and mutool read [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.grk][1] | Verify next-tier product-bug beads for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
