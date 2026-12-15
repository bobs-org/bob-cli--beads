# Bead: bob-cli-6s.8 — Navigation-hotkeys project-dependency model and recovery gate

[Bead Pages](../README.md) / [bob-cli-6s](README.md) / bob-cli-6s.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.0z.linker.w0` · **Assignee:** `bob-cli-6s.8` · **Size:** medium
**Created:** 2026-10-12 08:34:40 EDT · **Closed:** 2026-10-12 09:30:13 EDT
**Plan:** [202610/prj\_task\_dep\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/prj_task_dep_links.md)

## Description

nav-model: JS depends_on reader/splice, project block state, project-aware recovery index, ^prj never promoted, and opt-in empty-entry removal in the deferred Pomodoro cleanup.

## Notes

[2026-10-12T13:29:51Z · bob-cli-6s.8] PROPOSED FOLLOW-UP: bob-plugins npm test has 22 failures outside this phase (date-frozen fixtures vs 2026-10-12: roll-decay picker-single, cycler successor-polish/wiring completion dates; ledger-tools unblocked-glyph; decision-card keep counts; stage ranker 18ms vs 16ms). Navigation-hotkeys project-dependency, runtime-schedule, deferred-pomodoro, dependencies, and validate were green.

[2026-10-12T13:30:13Z · bob-cli-6s.8] Shipped bob-navigation-hotkeys 2.20.0 project depends_on reader/splice, getProjectBlockState, project-aware recovery gate, ADJ-11 walk-through (never promote ^prj), opt-in removeEmptiedEntries, parseTestYaml block lists, and Obsidian PDP1 reader test. Verified: npm run build; node --test scripts/test-navigation-project-dependencies.cjs (9/9) plus runtime-schedule, schedule-recovery, deferred-pomodoro, dependencies, schedule-writes/properties; npm run validate (6/6); fragments ≤1000; deployed with bob plugins sync -n -p bob-navigation-hotkeys. epic-symbols clean. Did not edit glossary/decisions (publish phase). Did not close parent epic.

[2026-10-12T13:41:25Z · bob-cli-6s.8--1] PROPOSED FOLLOW-UP: just check failed on known bob-cli-6m capture::r#ref percent-listen tests (failed_percent_listen_worker_keeps_listen_retry_guidance, percent_listen_reference_runs_existing_worker_and_installs_audio) — identical on clean master, unrelated to nav-model.

## Dependencies

- **Depends on:** [bob-cli-6s.1](bob-cli-6s.1.md) ✓ · ⧖ 2026-10-12
- **Blocks:** [bob-cli-6s.9](bob-cli-6s.9.md) ✓ · ⧖ 2026-10-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6y][1] | Check phase status/progress for in-flight epic that the user's change would reverse | 1 |
| read-by | [agent:bob-cli-6u.10][2] | Check whether the clean-base freshness plugin failures already have a tracking bead before recording the phase follow-up | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.6y.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6u.10/README.md

<!-- sase:referenced-by:end -->
