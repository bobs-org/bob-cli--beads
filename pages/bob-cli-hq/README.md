# Bead: bob-cli-hq — Previewed backfill: re-render pre-e9 generic Markdown ref PDFs so emoji and symbols print and extract

[Bead Pages](../README.md) / bob-cli-hq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-h8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md) · **Size:** large
**Created:** 2026-11-05 19:52:59 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-e9][1] | e9 fixed new generic Markdown renders; this backfills PDFs rendered before that fix |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e9/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add a previewed, opt-in backfill that re-renders existing generic Markdown reference PDFs
that were rendered before bob-cli-e9's fix (bob-cli 0e11f8b0, bob-cli-h8.11). Those PDFs
used DejaVu-only fonts with no fallback, so emoji and uncovered symbols (🍅 ✅ ⚠️ ▸ …)
print as missing glyphs, and the text layer carries U+FFFD/U+0000. The epic plan's
audit found U+FFFD in 193 of 498 `lib/chat/*.pdf` files with MuPDF.

Scope: a dry-run inventory that lists affected PDFs (for example by text-layer U+FFFD or
missing-glyph detection) and whether each has highlights or annotations. Re-render only
from the preserved write-once source Markdown
(decisions:reference-sources-are-preserved-write-once). Never clobber annotations:
skip or carry over annotated PDFs, and go only through the coordinated
`.forMerging` write path (decisions:open-pdf-writes-are-coordinated). Then report and
confirm before writing.


The bob-cli-h8 epic plan forbade re-rendering existing PDFs inside ref-pdf-emoji, because Highlights PDFs carry annotations and need a coordinated, previewed write. bob-cli-h8.11 proposed it as a follow-up.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hq: Previewed backfill: re-render pre-e9 generic Markdown ref PDFs so emoji and symbols print and extract [ready]"]
```
