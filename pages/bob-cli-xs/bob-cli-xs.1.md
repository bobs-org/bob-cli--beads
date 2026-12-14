# Bead: bob-cli-xs.1 — The \`prose:\` binding, the pure beat plan, checks and JSON

[Bead Pages](../README.md) / [bob-cli-xs](README.md) / bob-cli-xs.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.1` · **Size:** medium
**Created:** 2026-12-13 18:15:10 EST · **Closed:** 2026-12-13 19:34:35 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

## Description

prose_binding: parse and validate the album's `prose:` block, build the one pure narrative plan every later phase consumes, report findings and heading alignment, and publish it in `bob albums list -f json`.

## Notes

[2026-12-14T00:33:58Z · bob-cli-xs.1] PROPOSED FOLLOW-UP: the plan's 40 KB budget for the list JSON does not fit its own `albums[].prose` contract. On a scratch copy of the 71-beat pilot with approximated cues (~85 characters each), bound output is 115,236 bytes, about 45.3 KB more than today: 43.7 KB is the `prose` object and 1.6 KB the new schema fields. The contracted row fields alone take about 40.5 KB. I kept claims whole; clipping `lead` to 160 characters saves only about 4.2 KB. Whoever runs the pilot should remeasure with real cues and either accept about 45 KB or drop fields from the rows.

[2026-12-14T00:34:03Z · bob-cli-xs.1] HAND-OFF to bob-cli-xs.4 (prose_schema_op): (1) the parity row in src/native/props/editor_coverage.rs is ("album", "prose", Coverage::Deferred("album-prose-op")), because the table cannot name an op that does not exist. Turn it into Coverage::Op("prose.set") and delete "album-prose-op" from FOLLOW_UPS. (2) src/native/props/roles.rs:271 classifies only "record" | "walk_by" as album card keys; add "prose". (3) The fix text of album_prose_contract_incomplete can name prose.set once it exists. (4) choice.remove on the section field can leave stale keys under prose.sections; decide whether it should prune them.

[2026-12-14T00:34:09Z · bob-cli-xs.1] HAND-OFF to later phases: src/native/albums/prose_plan.rs is the one pure plan. build_plan takes the parsed PostOutline as an argument. ProsePlan::beats() gives every record once in story order, and active_beats() leaves out parked ones. prose_report::project_prose reads the bound note once and returns None when the album is unbound. bob-cli-xs.3: notices use the refusal code names; prose_host_parked is an extra plan-only code, reported on the fold. Group beats by Beat.host to build the `affected` list of prose_anchor_has_folds. JSON shape: a held binding publishes only note, note_title, section_field and state; rows in `loose`, `unsectioned` and `parked` also carry section and host, because their position does not say it. Anything wrong in the `prose:` block is a warning that holds only the prose behavior, never an error that invalidates the album.

[2026-12-14T00:34:35Z · bob-cli-xs.1] Done: the `prose:` block is parsed, validated and resolved in the registry; prose_plan.rs builds the pure beat plan; `bob albums check` and `bob records check` report album_prose_* findings with fixes; `albums[].prose` and prose_albums_v1 are in the list JSON; the schema fingerprint covers the block only when it exists; docs and CLI reference are updated.

Verified: `just check` passes (9604 lib tests and 4931 CLI tests, 0 failures), including a property test that the plan holds each record once in a fixed order. `just docs-gen` and `just docs-check` pass. No epic symbols left.

Live vault, read-only, HEAD build against this build: `albums check` text, `albums sync -d` and `records check` (text and JSON) are byte-identical, and sync reports no changes. `albums list` and `albums check` JSON went from 69,879 to 69,897 bytes; the only difference is the new capability.

Budgets: one read of the bound note (strace), within budget. Capture lanes, 18 compared at 9 runs each: no change beyond noise (parse-plain 29.3 to 30.1 ms, complete-hash 67.6 to 63.9 ms, complete-slash 540.6 to 553.4 ms). List JSON is OVER budget for a bound album: about 45.3 KB more on a scratch copy of the pilot with approximated cues, against 40 KB; see the PROPOSED FOLLOW-UP note. `albums list` took 939 ms before, 958 ms after when unbound, and 1085 ms when bound (debug builds, median of 12).

Not settled here: the parity row is Deferred until bob-cli-xs.4 adds prose.set, as the plan allows.

## Dependencies

- **Blocks:** [bob-cli-xs.3](bob-cli-xs.3.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.4](bob-cli-xs.4.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.5](bob-cli-xs.5.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.6](bob-cli-xs.6.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.7](bob-cli-xs.7.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.1/README.md) | [bob-cli-xs.1](bob-cli-xs.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`27a9925`](https://github.com/bobs-org/bob-cli/commit/27a9925cfd2eccccb698ba11c23ae4732389c4df) | feat(albums): bind an album to the post it feeds | [bob-cli-xs.1](bob-cli-xs.1.md) | 2026-12-13 19:49:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.1][1] | Find the note ordinal to correct | 3 |
| read-by | [agent:bob-cli-xs.13][2] | Collect measured budgets and follow-ups for the hand-off | 1 |
| read-by | [agent:bob-cli-xs.3][3] | See what landed in phase 1 | 2 |
| read-by | [agent:bob-cli-xs.4][4] | See what the predecessor phase landed | 4 |
| read-by | [agent:bob-cli-xs.5][5] | What phase 1 handed off | 1 |
| read-by | [agent:bob-cli-xs.6][6] | Check what the foundation phase landed and its notes | 2 |
| read-by | [agent:bob-cli-xs.7][7] | What phase 1 landed for the prose binding | 1 |
| read-by | [agent:bob-cli-xs.9][8] | Prerequisite/sibling phase progress for schema_prose_row | 1 |
| read-by | [agent:bob-cli-xs.land][9] | Need the child scope and notes | 1 |
| read-by | [agent:ir--code][10] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.5/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.6/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.7/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
