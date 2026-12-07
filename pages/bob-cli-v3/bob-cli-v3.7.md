# Bead: bob-cli-v3.7 — Launch-week backfill and memory records

[Bead Pages](../README.md) / [bob-cli-v3](README.md) / bob-cli-v3.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.84.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.84.final.w0.md) · **Assignee:** `bob-cli-v3.7` · **Size:** small
**Created:** 2026-12-06 13:55:54 EST · **Closed:** 2026-12-06 19:27:28 EST
**Plan:** [202612/empty\_gap\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)

## Description

closeout: run the approved launch-week backfill and write the approved decision record, supersession marks, and glossary entry.

## Notes

[2026-12-07T00:27:06Z · bob-cli-v3.7] PROPOSED FOLLOW-UP: `just check` fails on this host with pandoc 3.1.3 rejecting `commonmark_x+alerts` (25 lib + 6 CLI tests); already tracked by bob-cli-ul and reproduced on clean base in bob-cli-v3.3 #1. `code_catalog_preserves_source_and_maps_rendered_pages` also fails (block 4 page Some(1) vs Some(2)); its clean-base reproduction is recorded in bob-cli-va.1 #2. Not caused by closeout.

[2026-12-07T00:27:28Z · bob-cli-v3.7] Backfilled 4 launch-week bullets via cargo run: 2026-12-03 pins 0655, 0730, 1745; 2026-12-06 pin 1410. Repeat dry run was a no-op; both day lists show the needs-note rows. Added the approved empty-gap decision, partly superseded the two authorized records, updated the Gap Note glossary, regenerated memory and docs, and passed just lint and just docs-check. just check has the known clean-base Pandoc 3.1.3/commonmark_x+alerts failures and code_catalog page-map mismatch; recorded PROPOSED FOLLOW-UP citing bob-cli-ul and bob-cli-va.1. No epic symbols remain.

## Dependencies

- **Depends on:** [bob-cli-v3.3](bob-cli-v3.3.md) ✓ · ⧖ 2026-12-06
- **Depends on:** [bob-cli-v3.5](bob-cli-v3.5.md) ✓ · ⧖ 2026-12-06
- **Depends on:** [bob-cli-v3.6](bob-cli-v3.6.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-v3.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.7/README.md) | [bob-cli-v3.7](bob-cli-v3.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d2c2d05`](https://github.com/bobs-org/bob-cli/commit/d2c2d05368fbabab75e1b1106472d1d0d4f40b38) | docs(gaps): backfill launch week and record empty bullets | [bob-cli-v3.7](bob-cli-v3.7.md) | 2026-12-06 19:28:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v3.7][1] | Confirm the clean-base check failure follow-up was recorded before closing | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.7/README.md

<!-- sase:referenced-by:end -->
