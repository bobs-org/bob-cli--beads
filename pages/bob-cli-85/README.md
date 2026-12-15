# Bead: bob-cli-85 — Bob web-clip (Chrome/Skia) PDFs fragment words in PDFKit, so Highlights quotes come back split

[Bead Pages](../README.md) / bob-cli-85

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.4m.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4m.cld/README.md) · **Size:** large
**Created:** 2026-10-15 18:09:12 EDT · **Closed:** 2026-10-24 04:43:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-93][1] | Related PDF rendering context; different scope, see task description |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-93/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `scripts/web_clip/web_clip_render.py (Chromium page.pdf with template/reader.css) — the web-article route of bob ref create`

**Reproduction (2026-10-15, MacBook, macOS 26.5 PDFKit):**

1. Copy production Bob web-clip PDFs (HeadlessChrome 154 / Skia, rendered with `scripts/web_clip/template/reader.css`) to the Mac, for example `~/bob/lib/blogs/introducing_omnigent_meta_harness_combine_control_and_share_your_agents.pdf` and `~/bob/lib/blogs/harness_engineering.pdf`.
2. Build a reference vocabulary from MuPDF's extraction of the same file: `mutool draw -q -F txt -o - <pdf> > <pdf>.vocab.txt`. MuPDF extracts these files cleanly, so the probe measures only PDFKit-specific damage.
3. Run `swift pdfkit_probe.swift <pdf>.vocab.txt <pdf>`. The script is attached to the research report at `obsidian_note_pdf_snapshots__cld_assets/spike/pdfkit_probe.swift`. It selects every line with `PDFSelection.selectionsByLine()` and counts words that are not in the vocabulary.

**Results:**

| PDF | Words | Not in vocab | Rate | Examples |
| --- | --- | --- | --- | --- |
| omnigent web clip (Bob template) | 1207 | 77 | 6.38 % | `mnigen`, `agen ts` |
| harness_engineering web clip (Bob template) | 3326 | 213 | 6.40 % | `agen`, `wi th` |
| xelatex `create`-route PDF (`lib/chat/agent_catalog_pane.pdf`) | 7027 | 0 | 0.00 % | — |
| Spike Chrome print with `font-kerning: none; letter-spacing: 0` | 920 | 22 | 2.39 % | `bl ocked`, `pr oject` |

Real Highlights output agrees. `lib/blogs/introducing_omnigent_meta_harness_combine_control_and_share_your_agents.md` contains quotes such as `AP` / `Is`, `decisionsFor example`, and `git pushor`.


Every web article captured with `bob ref create <URL>`, plus every `URL %` capture and gkeep URL ingest, produces a PDF whose Highlights quotes can contain split or merged words. The damage flows into ref-note Highlights sections and annotation-derived follow-up tasks. The earlier web-URL research named this as an unverified risk and as the gating Mac test (research:202610/web_url_reference_pdf_capture/web_url_reference_pdf_capture__final.md §3.4/§6.4). This probe confirms that the Bob template does not avoid it. Candidate fixes: re-typeset `article.json` through xelatex or Typst (both read back at 0 % in the same probe), or find a Chromium-side mitigation (turning kerning off did not help).

## Notes

[2026-10-17T14:05:20Z · bob-cli-87.land] From bob-cli-87 land triage of bob-cli-87.1 note #1 (PROPOSED FOLLOW-UP): bob-cli-87.1 (commit ca88db3) vendored pinned static OTF/TTF faces in assets/print_fonts/ (Source Serif 4 Text, Inter incl. Inter Display SemiBold, JetBrains Mono, monochrome Noto Emoji; README lists version, source URL, SHA-256; OFL.txt included) and embeds them via note_snapshot/fonts.rs. They are candidates to replace the web-clip *-wght-*.woff2 variable fonts in src/scripts.rs so Skia embeds CID TrueType instead of Type 3. The web-clip route itself was deliberately left unchanged by bob-cli-87.

[2026-10-24T08:43:55Z · bob-cli-an.6.6.land] Verified by lander bob-cli-an.6.6, 2026-10-24. Commit 37594eb2 (phase bob-cli-an.6.6.4) points reader.css at the shared assets/print_fonts static faces (one include_bytes copy via src/print_fonts.rs), removes all 9 variable woff2 faces, and converts CFF OTF to glyf TrueType at print time. The phase measured the fixture: pdffonts shows Inter, SourceSerif4SmText, and JetBrainsMono all as CID TrueType with no /Type3, and pdftotext still finds 140 words. PDFKit on the Mac found 0/134 unknown words (0.00%), against the 6.52% Type 3 baseline. package-check measured 7.35 MiB, under the 8 MiB warning. The lander reran the adapter self-test (just check-web-clip-adapter) on integrated master; the browser-backed render ran, and its 'no Type 3 body fonts' and pdffonts checks passed. The lander also fixed an epic-caused leak in 339578cb: every render left about 1.8 MB of converted fonts in a /tmp/bob-clip-ttf-* directory, which is now removed at exit, confirmed by a constant directory count across runs. Existing library PDFs were not re-rendered.

## +1 Evidence

> **+1** by `research.4m.final` · 2026-10-15 18:27:51 EDT
> **Observed since:** 2026-10-15 18:12:01 EDT
>
> Independent impact evidence from real Highlights quotes on athena (master 8a3c561, 2026-10-15). For every ref note with highlights, quote words were checked against poppler's text of the same PDF. Chrome/Skia PDFs whose body fonts embed as Type 3 (5 docs, Bob reader template with variable woff2, e.g. steve_kinney_agent_memory, omnigent, gastown_readme): 88/1631 = 5.4% damaged, all intra-word splits (ublished, spectru, ueue, ultiple). Chrome/Skia PDFs whose fonts embed as CID TrueType (15 Mac-printed docs using static Helvetica Neue/Georgia/Menlo): 18/1643 = 1.1%, zero intra-word splits, only line/code-span join merges (intervalmust, callsase). pandoc+xelatex: 3/1558 = 0.19%. Skia emits Type 3 for variable fonts and CID TrueType for static TrueType, even within one PDF (lib/blogs/build_with_muse_code.pdf). Bob ships only *-wght-*.woff2 variable fonts (src/scripts.rs include_bytes!), so every web clip is Type 3. Likely fix: serve static TTF faces in reader.css, check pdffonts shows no Type 3, then rerun the PDFKit probe. A ~1% line-join merge residue may remain. Script and output: research 202610/area_project_note_reading_pdfs/area_project_note_reading_pdfs__final_assets/. The cld probe asset this bead cites moved to 202610/area_project_note_reading_pdfs/obsidian_note_pdf_snapshots__cld_assets/spike/pdfkit_probe.swift.
>
> **References:** file:explicit:1afbcd6444fe486c52a409fd

> **+1** by `research.4u.cld` · 2026-10-19 06:57:11 EDT
> **Observed since:** 2026-10-19 06:41:52 EDT
>
> Independent real-vault instance (2026-10-19): lib/blogs/gas_town_emergency_user_manual.md (web clip). The Highlights sidecar quotes read 'One of my B\neads crew', 'b\nd-4f43s', 'PR Sheriff.One' (closing quote and space lost), 'bottlenecked on jusone' (just one), and 'nowatching' (not watching). pdftotext -f 5 -l 12 on the same PDF reads 'Beads', 'bd-4f43s', 'Sheriff.” One', 'just one', and 'not watching' cleanly. The damage now reaches the rendered ref note ('B eads', 'b d-4f43s').

## References

- file:explicit:8104beeedf3bd7cf1c746e1a
- file:explicit:1afbcd6444fe486c52a409fd

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-85: Bob web-clip (Chrome/Skia) PDFs fragment words in PDFKit, so Highlights quotes come back split [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.4][1] | Need the original task bead that this phase resolves | 1 |
| read-by | [agent:bob-cli-an.6.6.land][2] | Lander bob-cli-an.6.6: confirm acceptance before closing the task | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6: rank bob-cli-85 for batch 3 | 2 |
| read-by | [agent:research.2u.cld][4] | Check whether the closed web-clip PDFKit word-fragment bead overlaps the emoji tofu report | 1 |
| read-by | [agent:research.4m.final][5] | Check whether lead research on Chrome Type 3 vs static TrueType quote damage corroborates or changes this web-clip bead | 1 |
| read-by | [agent:research.4u.cld][6] | Check whether the web-clip word-fragmentation bead covers the 'B eads' / 'jusone' quote artifacts seen in the gas town sidecar | 1 |
| read-by | [agent:research.4u.final][7] | Verify Highlights extraction damage bead cited by highlight merge research | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2u.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4m.final/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4u.cld/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4u.final/README.md

<!-- sase:referenced-by:end -->
