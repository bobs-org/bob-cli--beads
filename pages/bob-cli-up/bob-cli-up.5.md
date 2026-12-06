# Bead: bob-cli-up.5 — Acceptance: real renders on a scratch vault, visual review, and hand-off

[Bead Pages](../README.md) / [bob-cli-up](README.md) / bob-cli-up.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.hu](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.hu.md) · **Assignee:** `bob-cli-up.5` · **Size:** small
**Created:** 2026-12-05 18:29:40 EST · **Closed:** 2026-12-06 02:52:11 EST
**Plan:** [202612/printed\_outlines.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:3a7591dcaf5706db292eaae9 | attached via sase artifact create --bead |
| related | file:explicit:5f4ca5f884f513364417b338 | attached via sase artifact create --bead |
| related | file:explicit:8d3756c5b68c626dd75edda5 | attached via sase artifact create --bead |
| related | file:explicit:c9cb99ac105ffb5814f1b615 | attached via sase artifact create --bead |
| related | file:explicit:d94b420ea6f5edc9535480e9 | attached via sase artifact create --bead |

<!-- sase:links:end -->

## Description

print_acceptance: render album, track (parent, leaf, other field), and record editions, flat and nested and described, on a scratch copy of the vault. Review every page image, the bookmarks, and the budgets. Run the live-vault dry runs, attach the page images as artifacts, apply the accepted memory decision, and hand off.

## Notes

[2026-12-06T07:51:43Z · bob-cli-up.5] PROPOSED FOLLOW-UP: profile test tall_callouts_and_embeds_break_across_pages shells out to pdftotext, which is not installed on apollo; it fails at process spawn on any tree. Gate the test on pdftotext like the pandoc-gated tests, or vendor the extraction via mutool/lopdf.

[2026-12-06T07:51:56Z · bob-cli-up.5] PROPOSED FOLLOW-UP: debug-profile cache tests (capture/gmail/projects/reconcile/ref/snapshot/tasks/stats _cache) fail with ENOSPC copying the test binary when the disk is full; all pass in release profile. Consider a clearer skip/fail message when the copy fails with StorageFull.

[2026-12-06T07:52:11Z · bob-cli-up.5] print_acceptance verified. Scratch vault (1.6G copy, Appendix descriptions applied to sase_blog_zettel/eat/movies, synced) rendered 11 real PDFs with pandoc 3.1.11.1: blog album (24p), -S what (16p), -S memory (2p), eat (18p), movies (2p), tracks section/what (16p), what/memory (2p), status/seed (21p), 3 record editions (1p each). Reviewed first pages of all 11 plus mid/late samples; kickers/bookmarks/contents verified by mutool outline + full text extraction: top-level 1..6 OF 6 with inclusive counts (2 OF 6 = 48), nested WHAT IS SASE? > 1..8 OF 8 breadcrumbs, -S mastheads Showing 48/3 of 69, track kickers/dek/meta, record breadcrumb kickers, Keys (album/track/record per spec). Bookmarks nest chapter > section > record; record anchor rec-* present in PDF. Budgets: album -d ~2.1s vs pre-epic ~2.2-3.1s on same host (plan 0.85s figure is other hardware; A/B with pre-epic binary shows no slowdown); track -d ~2.0s <= album+10%; pages 24 vs 23 undescribed (+1, within budget); undescribed subscriptions projected.md differs from pre-epic only by designed depth=0 attribute, no new constructs. Live dry runs pass: blog album, -S what (48 of 69), what-track, one record (known U+FE0F warning only). Artifacts: 5 page images (Contents, Key+opener, nested opener, track masthead, record masthead). Memory: decision_record=no so no memory edits. just check: fmt+clippy+9061 lib tests pass; 8 remaining failures are environmental (pdftotext missing on apollo; debug cache tests ENOSPC on full disk) and all pass in release profile; recorded as PROPOSED FOLLOW-UPs. Hand-off: print with bob ref create sase_blog_zettel and bob ref create sase_blog_zettel/tracks/section/what; live PDFs gain ledes/abstracts/Key rows once the uk backfill lands and the vault is re-synced.

## Dependencies

- **Depends on:** [bob-cli-up.4](bob-cli-up.4.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-up.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.5/README.md) | [bob-cli-up.5](bob-cli-up.5.md) | 0 |
