# Bead: bob-cli-s3.4 — Two-stage \`%\` completion with live descriptions

[Bead Pages](../README.md) / [bob-cli-s3](README.md) / bob-cli-s3.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.6t.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.6t.linker.w0.md) · **Assignee:** `bob-cli-s3.4` · **Size:** large
**Created:** 2026-11-29 14:26:42 EST · **Closed:** 2026-11-29 23:10:28 EST
**Plan:** [202611/capture\_percent\_task\_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md)

## Description

complete: grouped Stage 1 `%` rows plus Stage 2 rows for `%f`, `%s`, `%z`, and `%p` with live dates, intervals, priority windows, and snooze times, chained by the existing continuation protocol and mirrored in shell completion.

## Notes

[2026-11-30T01:46:06Z · bob-cli-s3.4] PROPOSED FOLLOW-UP: Finish the snooze refusal-copy migration — at HEAD 4904aca6, src/native/snooze/when.rs:78 still returns "same-day only — Schedule (s:) defers to another day"; capture/snooze.rs:91 includes that message in its otherwise migrated %s1 refusal. Parent phase migrate required the Rust/JS snooze-card copy twin to move to Schedule (%s). Land agent should verify and coordinate that twin correction; no task bead created by this phase.

[2026-11-30T03:08:21Z · bob-cli-s3.4] Implemented the two-stage `%` completion contract. Stage 1 emits grouped item/task directives with owned `name`/`summary` and additive optional `group`, `kind`, and `continuation` fields; accepting a task directive resumes at the inserted directive end with `next_missing_field: false`. Directive and snooze contexts return `initial_selection: none`. Stage 2 provides `%f`/`%f0`, `%s` date presets and validated explicit dates, `%p<N>` configured priority windows, and `%z` time suggestions with normalized typed input and shared refusal copy. Parser acceptance and explanations now use shared directive-family, route, freshness, schedule, priority, and snooze policies; shell completion mirrors the continuation behavior and hides disabled rows. Representative responses: a task `%` row has `group: task`, `kind: directive`, and `continuation: {cursor: <inserted directive end>, next_missing_field: false}`; a follow-on `%z` suggestion has `group: task`, `kind: snooze`, and a concrete replacement such as `%z1530`. Added unit and CLI regression coverage. Full `just check` verification is pending.

[2026-11-30T04:10:28Z · bob-cli-s3.4--2] Closed by explicit `sase stitch create -B close` after create_commit landed 6ddb94c9 ("feat(capture): add directive completion menus"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-s3.4` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-s3.3](bob-cli-s3.3.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [bob-cli-s3.5](bob-cli-s3.5.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [bob-cli-s3.6](bob-cli-s3.6.md) ◐ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s3.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.4.md) | [bob-cli-s3.4](bob-cli-s3.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6ddb94c`](https://github.com/bobs-org/bob-cli/commit/6ddb94c90c6cbba3d5c0a265614a1a7e99ca1c17) | feat(capture): add directive completion menus | [bob-cli-s3.4](bob-cli-s3.4.md) | 2026-11-29 23:09:57 EST |
