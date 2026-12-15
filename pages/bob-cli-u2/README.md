# Bead: bob-cli-u2 — Note snapshots warn 'uncovered glyphs: U+FE0F' for emoji the print profile strips anyway

[Bead Pages](../README.md) / bob-cli-u2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ts.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md) · **Size:** small
**Created:** 2026-12-03 18:48:05 EST

## Description

Proposed by bob-cli-ts.4 (note #3, PROPOSED FOLLOW-UP), triaged by the bob-cli-ts land agent.

`bob ref create <note> --output <scratch.pdf>` prints `warning: uncovered glyphs: U+FE0F ️` for any vault note whose text carries emoji variation selectors, even though the printed PDF has no tofu: the note profile Lua filter strips variation selectors before TeX, so U+FE0F never reaches a font. The corpus gate on 2026-12-03 (bob-cli-ts.6 evidence, summary.md) shows the warning on body.md, cash.md, dev.md, job.md, job_email_recruiters.md and on the adventures, subscriptions and tv album editions; visual inspection of every page showed no missing glyphs.

Root cause: src/native/highlights_ref/note_snapshot/fonts.rs `covers()` deliberately reports U+FE0F as uncovered (so the glyph table never maps it, guarded by fonts.rs tests around line 371/411), and the two `warning: uncovered glyphs:` emitters in src/native/highlights_ref/create.rs (~line 2671 overwrite path, ~line 3883 create path) print the raw `glyph_coverage` result without dropping that intentionally-uncovered selector. Fix: filter U+FE0F (the selector note.lua strips) out of the user-facing uncovered-glyph warning in one shared place while keeping `covers()` semantics, with a test proving emoji+FE0F text warns nothing and a genuinely uncovered char still warns.

Impact: noise in every snapshot/album create and in corpus-gate reviews that trains readers to ignore real glyph warnings.

---

\## Bug

- **Location:** `src/native/highlights_ref/create.rs uncovered-glyph warning (~2671, ~3883); note_snapshot/fonts.rs covers()`

bob ref create body --output /tmp/x/body.pdf --no-audio  # prints warning: uncovered glyphs: U+FE0F although the PDF has no tofu

Noise on most snapshot and album creates; trains readers to ignore real glyph warnings

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u2: Note snapshots warn 'uncovered glyphs: U+FE0F' for emoji the print profile strips anyway [ready]"]
```
