# Bead: bob-cli-tz.9 — Entry points: Tracks cabinet, record chips, schema chips, index headings

[Bead Pages](../README.md) / [bob-cli-tz](README.md) / bob-cli-tz.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.9` · **Size:** medium
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-03 22:19:42 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

track_entry_points: add the Album Card Tracks cabinet, turn Record Card choice chips and Schema cabinet choice chips into track links that land on the record's section, and give Records cabinet group headings a quiet track link.

## Notes

[2026-12-04T03:19:32Z · bob-cli-tz.9] PROPOSED FOLLOW-UP: real-Electron cabinets run should click each tz.9 entry point (Tracks chip, record chip, schema chip, heading jump) — offline self-tests and handler-level click tests pass here, but this box has no xvfb/Obsidian

[2026-12-04T03:19:42Z · bob-cli-tz.9] Tracks cabinet (rank 55 provider 241tf, Sync attention, off/held teaching), record-chip track links with #record anchors, schema-chip track links (modal untouched), quiet heading jump (button chrome, group parsing intact). Verified: 365 unit tests pass across 21 suites incl. new test-ledger-tools-cabinet-tracks (13 tests); build:check, docs:inventory:check, docs:check pass; E2E lib specs updated for the new cabinet; vault synced via protected-build recipe (descendant deploy).

## Dependencies

- **Blocks:** [bob-cli-tz.10](bob-cli-tz.10.md) ✓ · ⧖ 2026-12-03
- **Depends on:** [bob-cli-tz.8](bob-cli-tz.8.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.9/README.md) | [bob-cli-tz.9](bob-cli-tz.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@c553787`](https://github.com/bobs-org/bob-plugins/commit/c553787a94e4b0cab4caa876fa9829bd982531ec) | feat(tracks): add Tracks cabinet and track entry-point links | [bob-cli-tz.9](bob-cli-tz.9.md) | 2026-12-03 22:20:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tz.9][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-tz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.9/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->
