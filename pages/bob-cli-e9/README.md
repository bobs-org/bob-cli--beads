# Bead: bob-cli-e9 — Emoji in generic Markdown ref PDFs print as missing glyphs (DejaVu-only fonts, no emoji fallback)

[Bead Pages](../README.md) / bob-cli-e9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.2u.cld` · **Size:** medium
**Created:** 2026-10-29 17:31:59 EDT · **Closed:** 2026-11-05 19:55:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-hq][1] | e9 fixed new generic Markdown renders; this backfills PDFs rendered before that fix |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hq/README.md

<!-- sase:links:end -->

## Description

Generic Markdown `bob ref create` renders (pandoc → XeLaTeX, `render_temp_pdf_from` in `src/native/highlights_ref/create.rs`) set `mainfont=DejaVu Serif`, `sansfont=DejaVu Sans`, `monofont=DejaVu Sans Mono` with no fallback face. Emoji used in agent research reports (🍅, ✅, ⚠️, …) therefore print as missing glyphs, and the PDF text layer carries U+0000 for them. Note snapshots do not have this problem: `note_snapshot/note.tex` ships `NotoEmoji-Regular.ttf` as `\BobFallbackFont` and routes uncovered codepoints through the glyph table in `note.lua`.

Evidence: `~/bob/lib/chat/now_tag_vs_in_progress_status.pdf`, page 2. The PyMuPDF text is `gives it a \x00. The hooks…` where the source Markdown has `gives it a 🍅`. The embedded fonts are DejaVu only. The same tofu appears in fresh renders with bob's pandoc flags (see `compare_current.png` in the research assets of `research:202610/ref_create_tables_vs_pdfkit_cell_selection__cld.md`).

Likely fix: reuse the note-snapshot font/glyph-table fallback (or a fontspec fallback) for the generic Markdown route, so uncovered codepoints render with Noto Emoji and extract as the right characters.

---

\## Bug

- **Location:** `src/native/highlights_ref/create.rs render_temp_pdf_from (-V mainfont/sansfont/monofont DejaVu, no fallback)`

bob ref create on any Markdown file containing an emoji such as 🍅, then extract the PDF text (e.g. ~/bob/lib/chat/now_tag_vs_in_progress_status.pdf page 2 shows 'gives it a \x00.'); the glyph prints as tofu

Every chat/research reference PDF that uses emoji shows tofu boxes, and highlighted quotes that cover them lose the character

## Notes

[2026-11-06T00:55:17Z · bob-cli-h8.land] Fixed by bob-cli-h8.11 in 0e11f8b0: generic Markdown PDFs route uncovered codepoints through the note-snapshot glyph table and bundled Noto fallback. highlights::create::ref_create_markdown_extracts_noto_fallback_glyphs passed on athena master 723af324 with pandoc, xelatex, and pdftotext present, so it actually ran. The backfill of existing PDFs is filed as bob-cli-hq.

## +1 Evidence

> **+1** by `research.2u.final` · 2026-10-29 18:50:36 EDT
> **Observed since:** 2026-10-29 17:37:05 EDT
>
> Independent impact scan by the table-research lead (2026-10-29), run on the synced vault from Linux. MuPDF text extraction (mutool draw -F txt) of all 498 lib/chat/*.pdf shows U+FFFD in 193 PDFs (39%), with 2,547 occurrences in total. Worst cases: plan_decisions_cross_surface_ux.pdf (94), prerequisite_blocks_line.pdf (76), task_relation_links.pdf (64), gtd_checklist_glyphs_and_recurrence_marks.pdf (61), inline_task_mention_backlinks.pdf (55). The cited case also reproduces: now_tag_vs_in_progress_status.pdf p2 'gives it a' is followed by U+FFFD (MuPDF) where the source has the tomato emoji. Caveat: U+FFFD counts any glyph without a Unicode mapping, so a few hits may be non-emoji symbols missing from DejaVu. The fix should still cover symbols as well as emoji.

## References

- file:explicit:2e7b9ec53745754460cf531c

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-e9: Emoji in generic Markdown ref PDFs print as missing glyphs (DejaVu-only fonts, no emoji fallback) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-h8.11][1] | Need the existing PDF backfill issue state for this phase | 1 |
| read-by | [agent:bob-cli-h8.land][2] | Verify close results | 2 |
| read-by | [agent:research.2u.final][3] | Need the candidate emoji-glyph report to check for duplicate | 1 |
| read-by | [agent:research.3b.final][4] | Confirm e9 evidence and file location before ranking it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2u.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md

<!-- sase:referenced-by:end -->
