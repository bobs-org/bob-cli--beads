# Bead: bob-cli-ts.4 — Album edition projection: classify, build the view, serialize the contract

[Bead Pages](../README.md) / [bob-cli-ts](README.md) / bob-cli-ts.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ji](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ji.md) · **Assignee:** `bob-cli-ts.4` · **Size:** medium
**Created:** 2026-12-03 10:56:54 EST · **Closed:** 2026-12-03 14:14:01 EST
**Plan:** [202612/album\_reading\_editions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md)

## Description

album_projection: add NoteKind::Album and NoteKind::Record, build the SnapshotView from AlbumEdition, project record bodies with record identity and same-album jumps, serialize exactly the contract, and record goldens for album and record editions.

## Notes

[2026-12-03T19:10:21Z · bob-cli-ts.4] PROPOSED FOLLOW-UP: Fix three baseline Clippy collapsible_if errors in capture/pomodoro_close.rs:368,385 and capture_language/clip_placement.rs:489 — same failures reproduced by just check on clean HEAD 8ac1c663 (ToolRun 7b2c5c52cfb4e361b4e71400de90845b); no related task bead was identified.

[2026-12-03T19:14:01Z · bob-cli-ts.4] Implemented album and record editions with projection/serialization goldens, same-album anchors, composite provenance, and profile PDF destinations. Verified 4 projection goldens, synthetic PDF destination render, album contract render/AST tests, and cargo check --all-targets. just check remains blocked by three Clippy collapsible_if errors reproduced on clean HEAD 8ac1c663; recorded as a proposed follow-up. Epic symbols were clear.

[2026-12-03T19:24:12Z · bob-cli-ts.4] PROPOSED FOLLOW-UP: Suppress U+FE0F from note-snapshot uncovered-glyph warnings when the Lua filter strips variation selectors before TeX — reproduced on adventures, subscriptions, and tv; visual inspection showed no tofu.

[2026-12-03T19:24:26Z · bob-cli-ts.4] PROPOSED FOLLOW-UP: Revisit live album page density against design estimates — SASE Blog Zettel rendered 16 pages vs ~11, eat 21 vs 14–17, and tv 4 vs ~2; contact sheets looked clean, but several body pages are sparse.

## Dependencies

- **Depends on:** [bob-cli-ts.2](bob-cli-ts.2.md) ✓ · ⧖ 2026-12-03
- **Depends on:** [bob-cli-ts.3](bob-cli-ts.3.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-ts.5](bob-cli-ts.5.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ts.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.4/README.md) | [bob-cli-ts.4](bob-cli-ts.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3eb3e17`](https://github.com/bobs-org/bob-cli/commit/3eb3e17e455799cd2a684317bf84d7887b80494c) | feat(note-snapshot): project album and record editions | [bob-cli-ts.4](bob-cli-ts.4.md) | 2026-12-03 14:26:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-ts.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md

<!-- sase:referenced-by:end -->
