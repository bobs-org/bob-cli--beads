# Bead: bob-cli-xs.6 — \`bob prose cues\`, the terminal view of the plan

[Bead Pages](../README.md) / [bob-cli-xs](README.md) / bob-cli-xs.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.6` · **Size:** small
**Created:** 2026-12-13 18:15:11 EST · **Closed:** 2026-12-13 20:47:29 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

## Description

prose_cues: add the read-only `bob prose cues NOTE` report, in color for people and JSON for agents.

## Notes

[2026-12-14T01:47:13Z · bob-cli-xs.6] PROPOSED FOLLOW-UP: docs/reference/json-outputs.md sits at its 6,000-word lint cap — adding the one `bob prose cues` row needed merging the `bob prose list` row into format/adopt; any later phase that adds a JSON row there must trim words or split the page.

[2026-12-14T01:47:23Z · bob-cli-xs.6] PROPOSED FOLLOW-UP: once `prose.set` ships (bob-cli-xs.4), the unbound message of `bob prose cues` could name that op beside the YAML it prints — `unbound_message` in src/native/prose/cues.rs.

[2026-12-14T01:47:29Z · bob-cli-xs.6] Done: `bob prose cues NOTE [-s SECTION] [-f json]` prints the plan of the album bound to NOTE and writes nothing.

- Human view: headings as they read in the post, anchors with lead, folds with cue, placed rows ticked and dim, then Parked and a "To fix" list. Anchors also show their cue, which the plan did not ask for. Finished sections still list their beats, because a terminal has nothing to unfold.
- `-s` takes a section number, heading words, a choice key or `preamble`, and brings subsections. A miss exits 2 and names near sections, or all of them when none is near.
- JSON is the `albums[].prose` object; `-s` narrows it and its counts.
- Exit 2 for an unbound note (prints the YAML that binds it) and for a held binding (reasons on stderr; JSON still printed). Exit 1 when a record can't be read; the plan still prints.

Verified: `just check` passes (15491 tests, 0 failures), `just docs-gen` and `just docs-check` pass, no epic symbols.

On a scratch copy of the pilot, bound and migrated from the arrow lines: all 71 beats come out in exactly the arrow order, and the JSON equals the list object. That copy took 0.27 s (debug build). On the live vault, read-only, the unbound post gives the binding hint (1.3 s, debug) and its checksum is unchanged.

Shared code touched: AlbumProjection now also carries the typed `prose` plan and record `fingerprints`; ProsePlan gained `narrowed`; the command catalog grew from 122 to 123 entries, and two tests pin that number.

## Dependencies

- **Depends on:** [bob-cli-xs.1](bob-cli-xs.1.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.12](bob-cli-xs.12.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.6/README.md) | [bob-cli-xs.6](bob-cli-xs.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0547d1e`](https://github.com/bobs-org/bob-cli/commit/0547d1ea18587f6a03b63a885b25203e14c5d744) | feat(prose): show the beats an album feeds a note | [bob-cli-xs.6](bob-cli-xs.6.md) | 2026-12-13 20:48:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.13][1] | Collect measured budgets and follow-ups for the hand-off | 1 |
| read-by | [agent:bob-cli-xs.6][2] | Confirm the close | 2 |
| read-by | [agent:bob-cli-xs.9][3] | Prerequisite/sibling phase progress for schema_prose_row | 1 |
| read-by | [agent:bob-cli-xs.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:ir--code][5] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
