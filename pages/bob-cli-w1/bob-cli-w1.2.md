# Bead: bob-cli-w1.2 — Make the edition omitted line print on every record-bearing edition

[Bead Pages](../README.md) / [bob-cli-w1](README.md) / bob-cli-w1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8n.plan` · **Assignee:** `bob-cli-w1.2` · **Size:** small
**Created:** 2026-12-08 14:29:06 EST · **Closed:** 2026-12-08 16:24:18 EST
**Plan:** [202612/hide\_tag\_note\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md)

## Description

edition-masthead: fix note.lua so bob-omitted renders without bob-stats, give Album, Track, and Record editions one shared omitted builder, and keep bookkeeping counters in the dry-run line only.

## Notes

[2026-12-08T21:24:18Z · bob-cli-w1.2] edition-masthead done: note.lua renders bob-omitted without bob-stats; shared masthead/dry-run omitted helpers with per-member legacy_omitted summed over printed records for Album/Track/Record; dry-run omitted lines now print for all three kinds; docs updated; 262 note_snapshot + 1402 highlights_ref lib tests pass, just lint and docs-check green, 5 album goldens + contract fixture regenerated

## Dependencies

- **Blocks:** [bob-cli-w1.4](bob-cli-w1.4.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.2/README.md) | [bob-cli-w1.2](bob-cli-w1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`64c8199`](https://github.com/bobs-org/bob-cli/commit/64c8199bc34fe703bc14d2a62f3b12b9b3e0b003) | feat(highlights): report bob-omitted independently of bob-stats | [bob-cli-w1.2](bob-cli-w1.2.md) | 2026-12-08 16:26:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-w1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.land/README.md

<!-- sase:referenced-by:end -->
