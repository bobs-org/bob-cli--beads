# Bead: bob-cli-ts.5 — Create integration: coverage check, dry run, -S groups, summary, docs, gate

[Bead Pages](../README.md) / [bob-cli-ts](README.md) / bob-cli-ts.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ji](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ji.md) · **Assignee:** `bob-cli-ts.5` · **Size:** medium
**Created:** 2026-12-03 10:56:54 EST · **Closed:** 2026-12-03 15:31:11 EST
**Plan:** [202612/album\_reading\_editions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md)

## Description

album_create: wire album editions through create and overwrite. Adds a post-render coverage check, dry-run album lines, -S group selection, -C legacy Source restore, summary stamping, help, docs, and a corpus gate that renders every album.

## Notes

[2026-12-03T20:30:33Z · bob-cli-ts.5] PROPOSED FOLLOW-UP: just check clippy gate fails on 3 pre-existing collapsible_if lints in untouched files (capture/pomodoro_close.rs:368,385 and capture_language/clip_placement.rs:489); reproduce identically on clean base, needs a small collapse refactor

[2026-12-03T20:30:49Z · bob-cli-ts.5] PROPOSED FOLLOW-UP: 5 lib golden tests fail identically on clean base (index_by_subgroups_appear_above_twelve_members, syntax_coverage_golden, pandoc_maps_every_contract_construct_to_tex, serializer_matches_the_hand_authored_complete_contract already noted on parent epic notes #1, projects_catalog_snapshot_keeps_open_rows_and_omits_closed); stale goldens from earlier phases need refresh with BOB_UPDATE_GOLDENS=1 on a toolchain host

[2026-12-03T20:30:55Z · bob-cli-ts.5] PROPOSED FOLLOW-UP: just check-scripts has 1 pre-existing failure in scripts/lib/install_ui live test (expects hardcoded compiling dependencies 87/235 frame); environment-dependent, unrelated to album work

[2026-12-03T20:31:11Z · bob-cli-ts.5] album_create done: -S emoji/case-insensitive group matching with needs-label and record refusal; post-render coverage check (missing_album_destinations + check_album_destinations) in create and -f overwrite with overwrite render-warning emission; dry-run album/omitted/showing/source-records lines and real-create shown lines plus large-edition warning; -S/-C help text; summary stamping via COMMON_USER_FIELDS/MARKER_EXTRA_ORDER/vault_note_summary in create+overwrite with order unit test; docs Album-editions subsection + records Related pointer (docs-gen/check pass); corpus gate renders every album note with passing harness test; 7 CLI album tests + 3 lib unit tests pass; fmt clean; remaining just-check clippy/test failures verified identical on clean base and recorded as PROPOSED FOLLOW-UPs

## Dependencies

- **Depends on:** [bob-cli-ts.4](bob-cli-ts.4.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-ts.6](bob-cli-ts.6.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ts.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.5/README.md) | [bob-cli-ts.5](bob-cli-ts.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4a36fbf`](https://github.com/bobs-org/bob-cli/commit/4a36fbfe9fa3e042268f0377d7046128a91d50a5) | feat(highlights): wire album create integration through create and overwrite | [bob-cli-ts.5](bob-cli-ts.5.md) | 2026-12-03 15:32:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.5][1] | check notes and remaining work | 2 |
| read-by | [agent:bob-cli-ts.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md

<!-- sase:referenced-by:end -->
