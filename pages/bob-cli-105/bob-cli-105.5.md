# Bead: bob-cli-105.5 — Capture \`!\`, Pomodoro \`x\`, and relation complete labels spawn through the planner

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.5` · **Size:** medium
**Created:** 2026-12-16 10:42:05 EST · **Closed:** 2026-12-16 19:45:26 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

rust_surfaces: route capture `!` and the completable picker, Pomodoro `x`/`=x` linked roots, and relation complete labels through the planner. Leave recurring descendants open under both tree policies. Refuse merges into a recurring task's reqs (A8) and correct every recurring refusal's copy. Contract changes are `!`; no Mac Swift work.

## Notes

[2026-12-17T00:45:02Z · bob-cli-105.5] PROPOSED FOLLOW-UP: took retirement tests took_override_fails_closed_without_silent_fallback and took_fresh_row_never_dedupes_against_prior_record fail on base (HEAD took commits 0d219e49/055ff47c); this phase touches no took code (git diff shows no took files), so they reproduce without these changes

[2026-12-17T00:45:11Z · bob-cli-105.5] PROPOSED FOLLOW-UP: just docs-check tutorial step SIGTERMs in this environment (OOM during rebuild); links/edit-links/search smoke all passed, and no docs/develop/decisions.md drift was introduced

[2026-12-17T00:45:26Z · bob-cli-105.5] rust_surfaces lands: capture ! and relation complete labels route recurring roots through plan_recurring_close(Done) with additive recurrence JSON and coded invalid/undated refusals; picker lists recurring as enabled (no sink, no disabled reason); Pomodoro x/=x routes recurring roots via planner and tree leaves recurring descendants open under both policies (C2); task_merge refuses recurring targets with merge_target_recurring + Notes-drawer hint (A8); all recurring copy names Bob/!/Task-Card instead of Tasks; docs updated (capture, task-merge, task-relations, task-dependencies, recurring-tasks surfaces, reference plugin, getting-started); Mac protocol needs no change. Verified: cargo fmt --check clean; lib 147 tests pass (tree, offer, completable, merge, relations cues, task_recur); CLI 144 pass (relations_complete/cancel/merge, note_bullets, successor_verdicts, complete_task_complete, close_minutes, merge). Took retirement failures and docs tutorial SIGTERM recorded as follow-ups (pre-existing/environmental).

## Dependencies

- **Blocks:** [bob-cli-105.13](bob-cli-105.13.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-105.4](bob-cli-105.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.5/README.md) | [bob-cli-105.5](bob-cli-105.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d09e0c5`](https://github.com/bobs-org/bob-cli/commit/d09e0c54adbbe18323d236451fde6ffcd88a6cca) | feat(recurring): route capture, pomodoro and merge close through recurring planner | [bob-cli-105.5](bob-cli-105.5.md) | 2026-12-16 19:47:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.10][1] | Need rust_surfaces status for remaining Obsidian Tasks copy | 1 |
| read-by | [agent:bob-cli-105.5][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.5/README.md

<!-- sase:referenced-by:end -->
