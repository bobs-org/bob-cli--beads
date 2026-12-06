# Bead: bob-cli-up.4 — Track editions: \`bob ref create \<track\>\` prints the chapter from source records

[Bead Pages](../README.md) / [bob-cli-up](README.md) / bob-cli-up.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.hu](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.hu.md) · **Assignee:** `bob-cli-up.4` · **Size:** medium
**Created:** 2026-12-05 18:29:40 EST · **Closed:** 2026-12-06 01:37:43 EST
**Plan:** [202612/printed\_outlines.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md)

## Description

track_editions: route album track pages to a new Track edition kind built by the album edition engine from the same pure planner `bob albums sync` uses. It gets a TRACK masthead with the description as dek and the stored tally as meta, own records first, then subtracks as nested sections. Add album-qualified names and alias titles, teaching refusals, dry-run lines, docs, and help. The commit carries `!` because the default name changes.

## Notes

[2026-12-06T06:37:23Z · bob-cli-up.4--3] PROPOSED FOLLOW-UP: Standardize the Pandoc version used by just check: system Pandoc 3.1.3 rejects the commonmark_x alerts extension. The same 17 library and 5 CLI failures reproduced on clean parent 911d146b; track real-create passed with Pandoc 3.1.11.1. The clean parent had one additional unrelated capture timing failure.

[2026-12-06T06:37:43Z · bob-cli-up.4--3] Track edition phase verified: cargo fmt --check, all 25 track unit tests, scratch PDF creation with Pandoc 3.1.11.1, and the corrected dry-run CLI test passed; docs-gen and all docs-check gates passed. just check failed only on baseline Pandoc 3.1.3 commonmark_x alerts errors; the same 17 library and 5 CLI failures were reproduced on clean parent 911d146b and recorded as PROPOSED FOLLOW-UP. epic-symbols reported no entries.

[2026-12-06T06:43:04Z · bob-cli-up.4--4] Verified track edition gates: cargo fmt --check passed again on 2026-12-06; prior close note records passing track unit, real-create, dry-run, and docs gates, plus clean-parent reproduction of the baseline Pandoc 3.1.3 failures as a PROPOSED FOLLOW-UP. epic-symbols has no entries.

## Dependencies

- **Depends on:** [bob-cli-up.3](bob-cli-up.3.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-up.5](bob-cli-up.5.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-up.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-up.4.md) | [bob-cli-up.4](bob-cli-up.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3d3a418`](https://github.com/bobs-org/bob-cli/commit/3d3a4183c95899b68f62e42826b60e37420e4e53) | feat(refs)!: add source-based track editions | [bob-cli-up.4](bob-cli-up.4.md) | 2026-12-06 00:33:20 EST |
| bob-cli | [`11b31ee`](https://github.com/bobs-org/bob-cli/commit/11b31ee1c815187837e9ddca7220998a9e9e699c) | test(refs): align track dry-run place count | [bob-cli-up.4](bob-cli-up.4.md) | 2026-12-06 01:39:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-up.4--1][1] | Need phase scope, design, governing epic decisions, and prior notes | 1 |
| read-by | [agent:bob-cli-up.4--3][1] | Verify phase closure and the final verification note before ending this turn | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-up.4.md

<!-- sase:referenced-by:end -->
