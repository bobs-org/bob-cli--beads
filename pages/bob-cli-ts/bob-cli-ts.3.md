# Bead: bob-cli-ts.3 — Print profile: album edition typography in note.lua and note.tex

[Bead Pages](../README.md) / [bob-cli-ts](README.md) / bob-cli-ts.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ji](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ji.md) · **Assignee:** `bob-cli-ts.3` · **Size:** medium
**Created:** 2026-12-03 10:56:54 EST · **Closed:** 2026-12-03 12:50:12 EST
**Plan:** [202612/album\_reading\_editions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md)

## Description

album_print: render the album projected-Markdown contract in note.lua and note.tex: masthead, two-column contents with page numbers, group openers, full cards, compact and bare rows, featured prose, micro-kickers, and bookmarks. Proven by a hand-authored contract fixture.

## Notes

[2026-12-03T17:49:54Z · bob-cli-ts.3] PROPOSED FOLLOW-UP: just check clippy gate fails on clean tree too (collapsible-if in capture/pomodoro_close.rs:368,385 and capture_language/clip_placement.rs:489 with clippy 1.95.0); pre-existing, unrelated to album_print -r recording pre-existing check failure per phase rules

[2026-12-03T17:50:12Z · bob-cli-ts.3] album_print done: note.tex AlbumMode/Contents/Group/Record/Field/Micro/Hairline macros + multicol (RENDER_TEX_PACKAGES tools); note.lua bob-kind album/record handlers (safe bobalbum labels, contents with pagerefs, run-in rows, hairlines, nbsp before ↗); fixtures album-contract (44 headers: 4 groups + 40 records) + album-record; 3 profile tests pass (tex macros, 10-page render with outline group→record, paired same-album link, no ??/Type3/overfull/tripwire, titles in contents+body); visual QA all 10 pages inspected; just check: fmt ok, my files clippy-clean, 3 clippy collapsible-if errors pre-existing on clean tree (recorded as follow-up)

## Dependencies

- **Depends on:** [bob-cli-ts.1](bob-cli-ts.1.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-ts.4](bob-cli-ts.4.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ts.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.3/README.md) | [bob-cli-ts.3](bob-cli-ts.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8ac1c66`](https://github.com/bobs-org/bob-cli/commit/8ac1c66323f3d4c93f0ff57a5d102b027a7392c6) | feat(note-snapshot): album edition typography in print profile | [bob-cli-ts.3](bob-cli-ts.3.md) | 2026-12-03 12:51:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-ts.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md

<!-- sase:referenced-by:end -->
