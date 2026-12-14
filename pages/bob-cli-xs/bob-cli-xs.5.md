# Bead: bob-cli-xs.5 — Story order in the index, tracks and PDF editions

[Bead Pages](../README.md) / [bob-cli-xs](README.md) / bob-cli-xs.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.5` · **Size:** medium
**Created:** 2026-12-13 18:15:10 EST · **Closed:** 2026-12-13 22:52:03 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:b4e40990a9b02bc10bcaa8c8 | attached via sase artifact create --bead |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

narrative_order: render a prose album's index, tracks and editions from the beat plan, nest folds under their anchors on section tracks, and prove every other album stays byte-identical.

## Notes

[2026-12-14T03:51:54Z · bob-cli-xs.5] PROPOSED FOLLOW-UP: Guarded JSON envelopes reject escaped emoji — `bob records update -i` (shared reader in src/native/albums/update/protocol.rs, also behind `bob albums update -i`) refuses valid JSON surrogate pairs such as "🚀" with "[envelope_duplicate_key]: invalid unicode scalar". Reproduced on the baseline binary (v0.9.0, before this phase), so it is not from this phase. Raw UTF-8 works. Any client that escapes non-ASCII text (Python json.dumps by default) hits it, including a scripted migrate_pilot batch that sets host or placement text with emoji.

[2026-12-14T03:52:03Z · bob-cli-xs.5] A prose album's index, track pages and printed editions now follow the beat plan's story order. Every other album keeps its exact bytes.

BUILT
- New src/native/albums/prose_story.rs: one `Story`, built from the beat plan, is the only sort key for the index, tracks and editions.
- Section tracks nest each fold one level under its anchor (numbers 1.1, past-H6 rule unchanged). The cue has its own `_Cue — …_` line, `order` never prints, and `host` prints only when the fold isn't under it. Parked records come last after `_Not in this draft_`, unnumbered.
- Every index writer (sync, records new/update/batch, albums update, capture) uses the same order, so the next sync has nothing to undo. Capture checks the bound note itself instead of loading every album; it can't see a second album naming the same note, which sync settles.
- A held or invalid binding gives the plain pages. Walk lines keep title order.
- Docs: index, tracks, numbering, walk and a new "Story order on generated pages" section in docs/records.md; album editions in docs/highlights-create.md.

VERIFIED on the tree merged with origin/master (includes xs.4 and xs.6)
- just check: 15527 passed, 0 failed. just docs-gen and just docs-check pass.
- Goldens of an unbound pilot-shaped album (index, all tracks, walk lines, edition) were written with unmodified code and still match. Bound goldens cover own records plus child sections, loose folds, parked records, the past-H6 clamp and an unset order. Also tested: second sync changes nothing, breaking and fixing the bound note switches the pages back and forth, printed track numbers equal stored ones, and the walk-order test is narrowed to unbound albums.
- Live vault, read-only, before vs after: `albums sync -d -f json` and `albums list -f json` identical, 0 changes over 8 albums and 312 records.
- Pilot on a scratch vault copy: bound with `prose.set`, role/host/order taken from the post's 71 arrow lines, then synced. The 71 active index rows match both the arrow order and `bob prose cues`. `albums check`: 0 errors, 0 warnings. A second sync changes nothing.
- Before/after `what` track and index: file:explicit:b4e40990a9b02bc10bcaa8c8

BUDGETS (p50, before → after, release builds)
- albums list -f json 394.7 → 399.5 ms; albums sync -d 459.1 → 445.2 ms.
- Capture lanes (25 runs, equally fresh binary copies): rewrite-alias 5.2 → 5.1, complete-record-ref 8.7 → 8.5, dry-run-plain 11.0 → 11.1, dry-run-typed 22.7 → 21.6, capture-targets 235.4 → 241.5, dry-run-link 379.1 → 384.8 ms.
- Bound pilot: albums list 298.3 ms vs 299.5 unbound, with no added read. A record capture opens the bound note once: 17.4 vs 16.6 ms.

FOR migrate_pilot: links inside `placement` print escaped on track pages, as other text fields do, so link-free cues read best.
No memory notes were edited. The live vault was not written. One PROPOSED FOLLOW-UP is noted above (envelope reader rejects escaped emoji; also on the baseline).

## Dependencies

- **Depends on:** [bob-cli-xs.1](bob-cli-xs.1.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.12](bob-cli-xs.12.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.5/README.md) | [bob-cli-xs.5](bob-cli-xs.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`54552f2`](https://github.com/bobs-org/bob-cli/commit/54552f2d2b63f3a8a2a6f86350ccccaa068a140e) | feat(albums): put a prose album's pages in story order | [bob-cli-xs.5](bob-cli-xs.5.md) | 2026-12-13 22:53:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.13][1] | Collect measured budgets and follow-ups for the hand-off | 1 |
| read-by | [agent:bob-cli-xs.5][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-xs.9][3] | Prerequisite/sibling phase progress for schema_prose_row | 1 |
| read-by | [agent:bob-cli-xs.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:ir--code][5] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
