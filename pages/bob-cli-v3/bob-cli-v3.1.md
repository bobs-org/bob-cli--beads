# Bead: bob-cli-v3.1 — bob-cli empty row kind, read-time join, JSON, and list/check

[Bead Pages](../README.md) / [bob-cli-v3](README.md) / bob-cli-v3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.84.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.84.final.w0.md) · **Assignee:** `bob-cli-v3.1` · **Size:** medium
**Created:** 2026-12-06 13:55:53 EST · **Closed:** 2026-12-06 16:02:52 EST
**Plan:** [202612/empty\_gap\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)

## Description

empty-rows: parse `- **HHMM**` as a pin-only Empty row, classify it in the join without touching any authored-note count, transform it in place on upsert, publish additive day_span and gaps JSON, bump the stats cache, and update the shared vectors and docs.

## Notes

[2026-12-06T21:02:41Z · bob-cli-v3.1] PROPOSED FOLLOW-UP: phase step 4 names STATS_CACHE_SCHEMA 2->3 and a stats-facts vault-cache row, but this tree has neither (stats builds GapNotesInputs fresh every run and vault-cache.md says stats uses no namespace); GapNoteFact round-trips kind empty plus children instead. Confirm with a later phase whether a cache bump is still wanted.

[2026-12-06T21:02:52Z · bob-cli-v3.1] empty-rows done and verified: Empty row kind parses (bare/colon/trailing-space pins, children, Note-over-Empty precedence), read-time classify_empty feeds day_span.gap_notes (empty_count/empty/stale_empty) and gaps list/check JSON (gaps[].empty, stale_empty, counts.empty) without touching authored noted/noteworthy/by_note/offers/Log Recall; upsert/clear/move_pin handle Empty in place; 26 shared vectors extended (no new groups); docs gap-notes/gap-time/json-outputs updated; lib gap_notes 65 pass, cli gap_notes 24 pass, full cli 4692 pass (8 pre-existing env failures identical on clean base), docs-check passes

## Dependencies

- **Blocks:** [bob-cli-v3.2](bob-cli-v3.2.md) ◐ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v3.4](bob-cli-v3.4.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v3.6](bob-cli-v3.6.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-v3.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.1/README.md) | [bob-cli-v3.1](bob-cli-v3.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`34b936c`](https://github.com/bobs-org/bob-cli/commit/34b936ca66d9f3674b9f9f787b8b410ee0802e7c) | feat(gap-notes): handle empty gap rows end to end | [bob-cli-v3.1](bob-cli-v3.1.md) | 2026-12-06 16:04:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v3.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.1/README.md

<!-- sase:referenced-by:end -->
