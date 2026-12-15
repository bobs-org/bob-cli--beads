# Bead: bob-cli-s8.5 — bob-cli: day\_span on capture-pomodoros --tasks and bob pomodoro --gaps

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.5` · **Size:** medium
**Created:** 2026-11-30 04:07:07 EST · **Closed:** 2026-11-30 17:04:51 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

## Description

agenda-gap-time: add the live day_span block to the idle agenda JSON on the lightweight daily path, a colored text ribbon to its human output, and the opt-in [GAPS] idle-line token.

## Notes

[2026-11-30T21:49:52Z · bob-cli-s8.5] PROPOSED FOLLOW-UP: reduce docs/reference/mac-capture/capture-panel.md below the 6,000-word reference budget — docs-check reports 6,010 words on this unchanged page; it is outside bob-cli-s8.5.

[2026-11-30T22:04:35Z · bob-cli-s8.5--1] PROPOSED FOLLOW-UP: remove the unused BTreeSet import in src/native/task_dependencies/moved_tests.rs; just check fails clippy -D unused on this line, which is already present in clean base commit 07e03f79.

[2026-11-30T22:04:51Z · bob-cli-s8.5--1] Implemented agenda day_span JSON/ribbon and pomodoro --gaps. Focused CLI suite (499 tests), cargo check --tests, and docs generation passed. The joined just check failed on the pre-existing unused BTreeSet import in src/native/task_dependencies/moved_tests.rs from clean base 07e03f79; recorded as PROPOSED FOLLOW-UP. Epic-symbol check is clear.

## Dependencies

- **Blocks:** [bob-cli-s8.10](bob-cli-s8.10.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.11](bob-cli-s8.11.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s8.3](bob-cli-s8.3.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.6](bob-cli-s8.6.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.5.md) | [bob-cli-s8.5](bob-cli-s8.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8f14d09`](https://github.com/bobs-org/bob-cli/commit/8f14d096b49fca654109c4c89509cae74b12d6b9) | feat(gap-time): add day-span capture and idle gaps | [bob-cli-s8.5](bob-cli-s8.5.md) | 2026-11-30 16:58:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
