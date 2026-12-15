# Bead: bob-cli-2s.3 — Bob Mac Capture: numbered, drop-aware start card

[Bead Pages](../README.md) / [bob-cli-2s](README.md) / bob-cli-2s.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.3f` · **Assignee:** `bob-cli-2s.3` · **Size:** medium
**Created:** 2026-09-30 08:28:32 EDT · **Closed:** 2026-09-30 10:37:36 EDT
**Plan:** [202609/start\_drop\_queued\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/start_drop_queued_links.md)

## Description

mac-start-drop: decode the new start fields tolerantly. Render numbered queued rows with NOW badges, dropped rows in place, a `Type ~2 to drop task 2` hint, and a `Dropped 2` summary. Color the new span. Preview a dangling `~`/`,` as a dimmed pending start with Start disabled. Add real-bob fixtures, tests, and README updates, gated by green macOS CI.

## Notes

[2026-09-30T14:37:36Z · bob-cli-2s.3] macOS CI green on 8a2047e (948 tests, 2 skipped, 0 failures): numbered drop-aware start card with merged tasks+dropped rows, n.circle badges, NOW capsules, drop teaching hints, Dropped summary, pending start state with Start disabled; real-bob fixtures for =~2, =~1,2,3, =#capture~2 plus 6 parse fixtures; README updated; no epic-symbol leftovers

## Dependencies

- **Depends on:** [bob-cli-2s.2](bob-cli-2s.2.md) ✓ · ⧖ 2026-09-30

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2s.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2s.land/README.md

<!-- sase:referenced-by:end -->
