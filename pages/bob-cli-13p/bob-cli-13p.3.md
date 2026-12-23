# Bead: bob-cli-13p.3 — Guard splits and explicit reopens in bob

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.3` · **Size:** medium
**Created:** 2026-12-22 16:25:55 EST · **Closed:** 2026-12-23 01:55:29 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

task-writes: reuse the TODO report and confirmation for task split, task restore --reopen and the project task in projects reopen.

## Notes

[2026-12-23T06:55:04Z · bob-cli-13p.3] PROPOSED FOLLOW-UP: `bob task split --section TITLE` never splits — it always lists the candidates and exits 2, because only --match, --nth and --bullet-ref count as a selection and all three conflict with --section. Predates this phase (seen on the clean base binary); docs/task-split.md §3 promises "split that section's bullets".

[2026-12-23T06:55:13Z · bob-cli-13p.3] PROPOSED FOLLOW-UP: capture_pomodoros_agenda::september_shaped_vault_finishes_fast failed once in the full lib run (278 ms) and once in three runs alone under host load, then passed twice on the unchanged tree. Already tracked by bob-cli-gz; code untouched by this phase.

[2026-12-23T06:55:29Z · bob-cli-13p.3] Split, restore --reopen and projects reopen ask with the shared agent_todo report and -A/--agent-todos. Verified on origin/master 76f2f9194 plus this change: 17 new CLI tests (preview = refusal report, no note edit or commit on refusal, usual bytes on approval, carried reqs, moved children, same-title tasks, renamed IDs, tagged ^prj, quiet cases, printed confirm run in a shell, signed agent first) and unit tests for rerun lines and replan drift in split and restore. Gate: cargo fmt, just lint, cli 5542 passed, lib 10993 passed with 1 known load flake (bob-cli-gz, passes on rerun), 49 other test binaries and doctests green, docs goldens regenerated, just docs-check passed. Breaking: needs ! in the commit.

## Dependencies

- **Depends on:** [bob-cli-13p.2](bob-cli-13p.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.8](bob-cli-13p.8.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.3/README.md) | [bob-cli-13p.3](bob-cli-13p.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f5a6132`](https://github.com/bobs-org/bob-cli/commit/f5a61323080c44c2c070e60004de4eb17db76a26) | feat(tasks)!: ask before a split or reopen arms a task that has TODOs | [bob-cli-13p.3](bob-cli-13p.3.md) | 2026-12-23 01:57:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Need sibling phase notes for acceptance | 1 |
| read-by | [agent:bob-cli-13p.3][2] | Check the phase notes before closing | 2 |
| read-by | [agent:bob-cli-13p.6][3] | Sibling phase notes for context | 1 |
| read-by | [agent:bob-cli-13p.7][4] | Consistency of split/carry gesture wording with the CLI | 1 |
| read-by | [agent:bob-cli-13p.8][5] | Need the bob side reopen confirmation contract | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.8/README.md

<!-- sase:referenced-by:end -->
