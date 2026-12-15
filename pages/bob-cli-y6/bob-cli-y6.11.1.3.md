# Bead: bob-cli-y6.11.1.3 — Tasks-command closes gain closed\_at

[Bead Pages](../README.md) / [bob-cli-y6.11.1](bob-cli-y6.11.1.md) / bob-cli-y6.11.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.11.md) · **Assignee:** `bob-cli-y6.11.1.3` · **Size:** medium
**Created:** 2026-12-15 00:53:33 EST · **Closed:** 2026-12-15 02:30:20 EST
**Plan:** [202612/plugin\_instant\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_instant_writers.md)

## Description

plugin-tasks-command-closes: after a Bob gesture runs a Tasks set-status command, add `closed_at` to the one closed occurrence (never a spawned recurrence), strip it on reopen, keep the close verify/settle/finalize chain intact, finish the docs and live checks, and deploy.

## Notes

[2026-12-15T07:30:20Z · bob-cli-y6.11.1.3] Verified: new cycler fragment 199f-tasks-command-instants.js — pure planTasksCommandInstantFollowUp({nextSymbol,line,lineDelta,readLine,minute,api}) plus TaskStatusCyclerTasksCommandInstantsMixin (sampleTasksCommandInstant samples getWitnessClock + getTaskInstantsApi once before the command; applyTasksCommandInstantFollowUp applies the planned replacements as minimal single-span edits right after tryExecuteTasksCommand, before the freshness stamp and Gmail notice). Wired into applyTasksCommandAndMaybeStamp (the only tryExecuteTasksCommand call), so Ctrl+Enter, Alt+]/Alt+[ cycling, completeTaskAtCursor, Pomodoro reopen and the ^prj lifecycle fallback all get it. Close (x/-): candidates line (delta 0) or line,line+1 (delta 1), exactly one #task closed in the requested state gets closed_at through api.taskInstants.place (recurring allowed post-spawn); a spawned open occurrence loses a cloned closed_at; a refused placement keeps no stale minute (same rule as the close twin); other deltas (onCompletion delete) write nothing. Reopen with delta 0 strips closed_at. Line count never changes, so every caller's lineDelta holds. Tests: scripts/test-tasks-command-instant-closes.cjs (16 tests, real resolver, Tasks-like fake writing [completion::]/[cancelled::]): plain Done + caret unchanged + separate follow-up edit, Cancel via cycling, recurring Done with spawn above and below (closed gains closed_at, next has none and exactly one date-only created), cloned stale closed_at stripped from spawn, reopen strips before freshness stamp, onCompletion delete writes nothing, no done date / midnight mismatch / ledger-tools missing leave Tasks bytes, verify+settle+locate+finalize on a stamped row (dependent recovered, finalize reads a settled note), idless row verifies/settles/locates, Pomodoro reopen path, static check that the sample precedes the command and the follow-up precedes freshness/Gmail. Identity audit: reran 26 Tasks-command suites with the resolver force-injected: 551/558, the misses are 6 exact date-only byte pins (closes, successor links, dependent recovery all still succeed) plus one suite that needed npm ci and then passed 55/55. Gates: npm test exit 0 (unit 12405 pass/0 fail, perf 48/48 incl. bundle budgets; cycler 1722517 <= 1758654, budgets file untouched), npm run docs:check pass, bob-cli just docs-check pass; all fragments <= 1000 lines (180 at 972); shared fixture vectors byte-identical to bob-cli master (untouched). Docs: bob-cli task-instants Rollout lists Tasks-command closes (raw checkbox click/Tasks modal still no minute), date-marks live-verification items (O 19:15, Ctrl+Enter 19:42, recurring stamps only closed occurrence, reopen drops minute); bob-plugins task-status-cycler.md Tasks follow-up paragraph. bob plugins sync deployed task-status-cycler on athena. scripts/test-obsidian-task-settle-undo.cjs (live-Obsidian e2e, not in npm test) fails identically on the clean base tree (Obsidian exits before the scratch vault opens).

## Dependencies

- **Depends on:** [bob-cli-y6.11.1.2](bob-cli-y6.11.1.2.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.11.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.3/README.md) | [bob-cli-y6.11.1.3](bob-cli-y6.11.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d1f1583`](https://github.com/bobs-org/bob-cli/commit/d1f1583a62820e6ef263d58e2066f86b51ac16f1) | docs(task-instants): list the Tasks-command closes that stamp closed\_at | [bob-cli-y6.11.1.3](bob-cli-y6.11.1.3.md) | 2026-12-15 02:31:31 EST |
| bob-plugins | [`bob-plugins@be30386`](https://github.com/bobs-org/bob-plugins/commit/be3038677ce38ee83370befc01a887f89fab4452) | feat(tasks): stamp witnessed close minutes after Tasks set-status commands | [bob-cli-y6.11.1.3](bob-cli-y6.11.1.3.md) | 2026-12-15 02:32:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.11.1.2][1] | check whether phase 3 is concurrently being worked | 1 |
| read-by | [agent:bob-cli-y6.11.1.3][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.11.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md

<!-- sase:referenced-by:end -->
