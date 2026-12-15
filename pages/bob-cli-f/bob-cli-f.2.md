# Bead: bob-cli-f.2 — Rewrite quote.md as Obsidian quote callouts

[Bead Pages](../README.md) / [bob-cli-f](README.md) / bob-cli-f.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tt](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.tt/README.md) · **Assignee:** `bob-cli-f.2` · **Size:** medium
**Created:** 2026-08-06 07:33:58 EDT · **Closed:** 2026-08-06 07:37:24 EDT
**Plan:** [plans:202608/modernize\_quote\_and\_podcasts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/modernize_quote_and_podcasts.md)

## Description

quote: convert all 32 zorg quote bullets in `quote.md` into `> [!quote]` callouts with human-readable block IDs, drop the dead zorg frontmatter and self-referential `[[quote]]` noise, and preserve every outbound wikilink and URL verbatim.

## Notes

[2026-08-06T11:37:24Z · bob-cli-f.2] Rewrote ~/bob/quote.md as 32 > [!quote] callouts (backup at /tmp/bob_modernize_backup/quote.md). Verified: link-safety precondition still 0 inbound [[quote#^...]] refs before editing; 32 callouts / 32 block IDs, slugs match the plan table exactly and in file order; zero ^z- anchors, NNNNNN#XX prefixes, ID::/LID:: or ====== banners remain; frontmatter is exactly parent: "[[mind]]" with all zorg_* keys gone; all 3 URLs and all 12 distinct outbound wikilinks (incl. the 4x [[podcasts#^z-241027-07|twit]]) diff character-for-character against the backup, with only the 14 self-referential [[quote]] links dropped and [[lit_notes]] added per the plan's target shape; every wikilink target resolves to an existing note; %yeats/%feynman/%joshuai counts unchanged; git status shows only M quote.md from this phase, nothing committed. Judgment call: the plan's rules text says attribution goes on its own '> — Source' line, but all three of its worked examples put short attributions on the callout title line — I followed the examples for short attributions and used a separate '> — Source' line only for the three long block quotes (honesty-blunt-instrument, trump-lost-2020, satisficing).

## Dependencies

- **Blocks:** [bob-cli-f.3](bob-cli-f.3.md) ✓ · ⧖ 2026-08-06
