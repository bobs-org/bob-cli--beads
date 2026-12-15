# Bead: bob-cli-2o.2 — Vault: NOW chip, NOW section, and the gtd\_daily chore swap

[Bead Pages](../README.md) / [bob-cli-2o](README.md) / bob-cli-2o.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.38` · **Assignee:** `bob-cli-2o.2` · **Size:** small
**Created:** 2026-09-29 18:09:56 EDT · **Closed:** 2026-09-29 18:13:12 EDT
**Plan:** [202609/pomodoro\_plan\_budget\_now\_tag.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/pomodoro_plan_budget_now_tag.md)

## Description

vault-now: add a NOW chip and a `### NOW Tasks` section to `dash.md`, and replace the three migrate/review chores in `gtd_daily.md` with one daily pick and one weekly review, so the trial can start without waiting for code.

## Notes

[2026-09-29T22:13:12Z · bob-cli-2o.2] vault-now done: dash.md gained NOW chip first in bar (counts.now from same active/dependencyBlocked sets, n/15 hard cap, purple accent, task-count-over red modifier, cap in aria-label) plus ### NOW Tasks section (not done + tags include #now + sort by priority) above WIP; gtd_daily.md 3 open chores cancelled with [cancelled:: 2026-09-29] and 2 new chores added (Pick today scheduled 2026-09-30, Weekly review scheduled 2026-10-05). Verified: dataviewjs passes node --check; NOW Tasks block query parses via bob query --tasks (0 tasks, none tagged yet); vault-sync pushed, status JSON local==remote no errors; only dash.md+gtd_daily.md changed, no daily notes touched; no epic-symbols.

## Dependencies

- **Blocks:** [bob-cli-2o.13](bob-cli-2o.13.md) ✓ · ⧖ 2026-09-29

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.s.cdx][1] | Research bob-cli-2o implementation and closure evidence | 1 |
| read-by | [agent:research.s.cld][2] | Research report on what bob-cli-2o phases implemented and any deviations | 1 |
| read-by | [agent:research.s.grk][3] | Need phase close notes and what shipped for bob-cli-2o research | 1 |
| read-by | [agent:research.s.mus][4] | research bob-cli-2o epic phase scope for report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.grk/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.mus/README.md

<!-- sase:referenced-by:end -->
