# Bead: bob-cli-y7.3 — Plugin heading-words parity (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-y7](README.md) / bob-cli-y7.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6q.plan.md) · **Assignee:** `bob-cli-y7.3` · **Size:** small
**Created:** 2026-12-14 20:28:12 EST · **Closed:** 2026-12-14 21:49:03 EST
**Plan:** [202612/merge\_beats\_outline.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md)

## Description

heading-parity: make beatsHeadingWords byte-identical to Rust heading_words, tested against the fixture copied from bob-cli, and route every plugin heading-to-choice pairing through it.

## Notes

[2026-12-15T02:48:46Z · bob-cli-y7.3] PROPOSED FOLLOW-UP: Prose Card outline jump uses a non-bob section-number strip — proseNoteCardHeadingTitle/proseNoteCardHeadingMatches in bob-plugins 249p-plugin-prose-note-card-outline.js strip with /^\d{1,3}(?:\.\d{1,3})*\.?\s+/ (eats the "3 " in "## 3 Things") and compare by substring, so a "3 Things" outline section misses its own line and falls back to the heading index; route it through beatsStripSectionNumber/beatsHeadingWords (merged-outline y7.5 owns this fragment, so left alone here).

[2026-12-15T02:48:51Z · bob-cli-y7.3] PROPOSED FOLLOW-UP: Pin the Rust-vs-JS heading-words edges in the shared fixture — add bob-cli tests/fixtures/prose/heading_words.json cases for final sigma ("ΟΔΟΣ ΣΑΣ" -> "οδοσ σασ"), a non-ASCII digit section number ("١. Foo" -> "foo"), a leading U+FEFF ("1 foo"), a leading U+0085 ("foo"), and U+00A0 after a number ("1 foo"); today only the plugin test asserts them (values checked against a verbatim Rust copy), then re-copy the fixture into bob-plugins scripts/fixtures/prose.

[2026-12-15T02:49:03Z · bob-cli-y7.3] beatsHeadingWords (bob-plugins 241tl) now mirrors Rust heading_words step for step: Unicode-digit section-number strip with [ \t]+|$ and White_Space trim (beatsStripSectionNumber), trailing ^block-id, [text](url)/[^n], wikilinks/code/emphasis like strip_inline_markup, NFC, apostrophe join unless before U+FE0F/U+20E3, emoji to space, [\p{Alphabetic}\p{N}], per-char toLowerCase (no final sigma), whitespace collapse. Copied bob-cli tests/fixtures/prose/heading_words.json unchanged to scripts/fixtures/prose/ and asserted all 39 cases in test-ledger-tools-cabinets-beats.cjs, plus Rust-verified edge cases and a markup/wikilink/emoji/block-id beatsSectionLine pairing test. Schema Card schemaProseHeadingValue now strips through beatsStripSectionNumber; beatsSectionLine, schemaProseHeadings/Sections/KeepHeadings/HeadingOptions already pair via beatsHeadingWords. Verified: 0/20000 mismatches in a differential fuzz against a verbatim Rust copy (same regex 1.12.3 / unicode-normalization 0.1.25), which caught the old impl on 13634; npm test 12189 tests 0 fail; npm run docs:check passed; bob plugins sync deployed bob-ledger-tools.

## Dependencies

- **Depends on:** [bob-cli-y7.1](bob-cli-y7.1.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y7.5](bob-cli-y7.5.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.3/README.md) | [bob-cli-y7.3](bob-cli-y7.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@da008a7`](https://github.com/bobs-org/bob-plugins/commit/da008a70a5caf3b3b77184e28e745425fcd7243f) | fix(beats): read heading words exactly as bob does | [bob-cli-y7.3](bob-cli-y7.3.md) | 2026-12-14 21:49:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y7.5][2] | Read handoff notes from prerequisite phases for merged outline | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md

<!-- sase:referenced-by:end -->
