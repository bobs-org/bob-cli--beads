# Bead: bob-cli-u3 — Note snapshot print profile drops ⇄ (U+21C4): no bundled fallback covers the Arrows block

[Bead Pages](../README.md) / bob-cli-u3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ts.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md) · **Size:** small
**Created:** 2026-12-03 18:48:20 EST

## Description

Proposed by bob-cli-ts.6 (note #1, PROPOSED FOLLOW-UP "Whole-corpus missing glyph"), triaged by the bob-cli-ts land agent. Reproduced independently by the land agent on 2026-12-03 with the installed bob.

Repro: `BOB_HIGHLIGHTS_KEEP_WORKDIR=1 bob ref create bob --output /tmp/x/bob.pdf --no-audio` prints `warning: uncovered glyphs: U+21C4 ⇄` and `warning: missing glyph: Missing character: There is no ⇄ (U+21C4) in font [fonts/SourceSerif4SmText-Reg…`. The ⇄ comes from authored link aliases embedded into bob.md (e.g. done/bob_done.md `[[ref/chat/prose_section_extract_inline_guide|Prose notes ⇄ prose sections in Obsidian]]`, done/dev_done.md `Mac ⇄ athena SSH clipboard…`).

Root cause: the note-snapshot print profile's glyph fallback (bundled fonts + glyph table in src/native/highlights_ref/note_snapshot/fonts.rs / glyphs.lua) has no font covering U+21C4 (Arrows block), so XeLaTeX drops the character. Fix: route the Arrows block (at least U+2190–U+21FF) to a bundled font that covers it, or add one, and extend the glyph-table test so ⇄ selects a covering font.

Impact: the printed PDF silently loses the character; the whole-vault corpus gate (scripts/dev/note_snapshot_corpus_gate) fails on missing-glyph warnings for bob.md.

---

\## Bug

- **Location:** `src/native/highlights_ref/note_snapshot/fonts.rs glyph fallback / glyphs.lua`

bob ref create bob --output /tmp/x/bob.pdf --no-audio  # warning: missing glyph: There is no ⇄ (U+21C4) in font SourceSerif4SmText

Printed snapshot silently loses the character; whole-vault corpus gate fails on missing-glyph warnings

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u3: Note snapshot print profile drops ⇄ (U+21C4): no bundled fallback covers the Arrows block [ready]"]
```
