# Bead: bob-cli-v3.3 — bob-cli capture, reconcile, and gcal sync hooks

[Bead Pages](../README.md) / [bob-cli-v3](README.md) / bob-cli-v3.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.84.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.84.final.w0.md) · **Assignee:** `bob-cli-v3.3` · **Size:** medium
**Created:** 2026-12-06 13:55:53 EST · **Closed:** 2026-12-06 18:54:21 EST
**Plan:** [202612/empty\_gap\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)

## Description

sync-hooks: run the planner inside the atomic daily-note writes of capture, bob task reconcile (today, healing hand edits), and bob gcal sync (today and yesterday), with a capture bench before and after.

## Notes

[2026-12-06T23:54:03Z · bob-cli-v3.3] PROPOSED FOLLOW-UP: just check leftover on this host is pandoc 3.1.3 commonmark_x+alerts (`The extension alerts is not supported for commonmark_x`) — 25 lib + 6 CLI snapshot/meeting/ref tests; already tracked by bob-cli-ul. Not caused by sync-hooks.

[2026-12-06T23:54:21Z · bob-cli-v3.3] sync-hooks landed: empty-bullet planner runs inside capture (after follow/-g, including dry-run staging), bob task reconcile (today, bullets-only healing), and bob gcal sync (today and yesterday only when the gcal plan already rewrites the note). Verified capture/task_status_hooks/tick/gap_notes CLI 2663 ok, gcal_sync 124 ok, snooze_writer_audit 11 ok, just docs-check ok, epic-symbols none. Capture bench A/B vs HEAD e49923cd: dry-run-plain p95 +6.8%, typed +5.3%, start -20.8%, link -2.7% (under 20% cap). just check leftover is host pandoc 3.1.3 alerts (bob-cli-ul). Golden churn updated for settled >=15m gaps; close-selection fixtures opt out via gaps.track_empty: false; gcal harness defaults track_empty false.

## Dependencies

- **Depends on:** [bob-cli-v3.2](bob-cli-v3.2.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v3.7](bob-cli-v3.7.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-v3.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.3/README.md) | [bob-cli-v3.3](bob-cli-v3.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`93fc009`](https://github.com/bobs-org/bob-cli/commit/93fc009ed220f8ae021e9301198313d313177ac0) | feat(gaps): hook empty-bullet planner into capture, reconcile, and gcal | [bob-cli-v3.3](bob-cli-v3.3.md) | 2026-12-06 18:55:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v3.3][1] | Need the phase scope, notes, and design file | 4 |
| read-by | [agent:bob-cli-v3.7][2] | Need the existing tracker and prior clean-base evidence for the Pandoc check failure | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.7/README.md

<!-- sase:referenced-by:end -->
