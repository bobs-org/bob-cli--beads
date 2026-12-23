# Bead: bob-cli-13p.8 — Warn on explicit Obsidian reopens

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.8` · **Size:** medium
**Created:** 2026-12-22 16:25:57 EST · **Closed:** 2026-12-23 02:58:30 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

reopen: guard local and linked reopen gestures and handle bob's archive and project reopen confirmations.

## Notes

[2026-12-23T07:58:01Z · bob-cli-13p.8] PROPOSED FOLLOW-UP: Alt+] / Alt+[ on a link or embed of an archived task reopens it in place, leaving an open task inside done/ — Ctrl+Enter restores it through `bob task restore -r`, but cycleResolvedTranscludedTaskTarget (task-status-cycler 160) and the embed half of Ctrl+Enter (closeOrReopenTranscludedTaskLine) write `[*]`/`[ ]` straight into done/<note>_done.md. Reproduced on the clean base 8fee66db with `- ![[done/work_done#^host]]` and Alt+[. These writes now ask about TODOs with the local card, so nothing goes live unasked; the misplaced open task is the remaining defect.

[2026-12-23T07:58:11Z · bob-cli-13p.8] PROPOSED FOLLOW-UP: Remove two unused Task Status Cycler methods — toggleActiveTranscludedTaskOpenDone and reopenTranscludedTaskTarget in 160-plugin-completion.js have no caller in any plugin source or test; 160 sits near the 1000-line cap.

[2026-12-23T07:58:22Z · bob-cli-13p.8] For the accept phase: no real-Obsidian run was done here, because apollo has no xvfb-run. Also, the bob installed on apollo (0.10.0+174.gd2e9eba) predates --agent-todos, so archive and ^prj reopens there still go through without a question until that host gets a newer bob. The plugins pass -A only after bob has returned a report, so an older bob keeps working.

[2026-12-23T07:58:30Z · bob-cli-13p.8] Reopening a tagged task with TODOs now asks first in Task Status Cycler: single and counted Alt+]/Alt+[, Ctrl+Enter on tasks, links and embeds, Pomodoro reopens, and repeating tasks (including the steps they take back). One card per gesture for local writes; every write rechecks its own row on the exact text, and a stale one stays closed. Archive and ^prj reopens show bob's report and pass its digest only after a yes; a mismatch asks again; a signed-agent refusal is never retried or written locally. Closes, open-lane changes, cascades and undo stay quiet. Supporting changes: agentTodoGuard v2 (partial verify), taskRecur commitReopenReversal expected, projectLifecycle agentTodos. Also fixed: a counted reopen of a repeating task could overwrite the task lines below it. Verified on bob-plugins b8d4bdcd: build check, validate, unit 14073 pass / 0 fail, perf 62 pass, docs:check, and bob plugins sync (deployed bundles match). 24 new reopen tests. No real-Obsidian run (no xvfb-run on apollo).

## Dependencies

- **Blocks:** [bob-cli-13p.11](bob-cli-13p.11.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13p.3](bob-cli-13p.3.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13p.5](bob-cli-13p.5.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13p.7](bob-cli-13p.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.8/README.md) | [bob-cli-13p.8](bob-cli-13p.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@80edc3b`](https://github.com/bobs-org/bob-plugins/commit/80edc3bb1c559cff2dcbb343cec856a92ef57112) | feat(tasks): ask before reopening an agent task with TODOs | [bob-cli-13p.8](bob-cli-13p.8.md) | 2026-12-23 02:59:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Need sibling phase notes for acceptance | 1 |
| read-by | [agent:bob-cli-13p.8][2] | Need the phase scope and design file | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.8/README.md

<!-- sase:referenced-by:end -->
