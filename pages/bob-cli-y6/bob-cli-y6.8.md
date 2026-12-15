# Bead: bob-cli-y6.8 — Date marks show today's minute

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.8` · **Size:** large
**Created:** 2026-12-14 20:23:41 EST · **Closed:** 2026-12-15 00:36:12 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

date-mark-display: fold each companion into its date's mark so today reads `+ 19:15` / `✓ 19:42` / `⊘ 08:03`, with exact-minute tooltips, Tasks-result carriers, rollover, repair pills, and accessible names; deploy with `bob plugins sync`.

## Notes

[2026-12-15T05:36:23Z · bob-cli-y6.8.1.land] Phase verified complete via child epic bob-cli-y6.8.1 (closed): bob-plugins 15221d09 + c6915da7 and bob-cli e42e4c3e7 + 1b83084ed implement plan §5 (minute label/tooltip/lead, Live Preview fold and pair-linked reveal, repair pills, reading-view and Tasks-result carriers, short mode glyph-only, data-time rollover, focusable minute marks with focus/tap tooltip, additive api.dateMarks time). npm test, npm run docs:check, and just docs-check green; epic-symbols for bob-cli-y6.8: none. HOSTS STILL TO SYNC (checked .bob-deploy.json over tailnet SSH 2026-12-15): athena is current (vault byte-identical to c6915da7). apollo is at 42810051 (pre-epic, no minute display). The Mac is at 15221d09 (Live Preview minutes only, missing c6915da7's reading-view, Tasks-results, rollover, and accessibility work). Both need 'bob plugins sync' before the y6.9/y6.11 writers' companions render as minutes there.

## Dependencies

- **Blocks:** [bob-cli-y6.11](bob-cli-y6.11.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [bob-cli-y6.7](bob-cli-y6.7.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y6.9](bob-cli-y6.9.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.8.md) | [bob-cli-y6.8](bob-cli-y6.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.8.1.land][1] | Need the parent phase scope and notes to close it after the child epic lands | 2 |
| read-by | [agent:bob-cli-y6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
