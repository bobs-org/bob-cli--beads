# Bead: bob-cli-y6.9.1.2 — Task Split, req carry, and Keep births

[Bead Pages](../README.md) / [bob-cli-y6.9.1](bob-cli-y6.9.1.md) / bob-cli-y6.9.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.9.md) · **Assignee:** `bob-cli-y6.9.1.2` · **Size:** small
**Created:** 2026-12-15 00:50:21 EST · **Closed:** 2026-12-15 04:08:58 EST
**Plan:** [202612/rust\_birth\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_birth_writers.md)

## Description

split-keep-births: stamp Task Split and Close Card req-carry births from the gesture clock with an optional `now` input in the shared task_split vectors, and stamp Google Keep imports from Keep's own creation instant; docs task-split, gkeep, and the task-instants rollout.

## Notes

[2026-12-15T09:08:53Z · bob-cli-y6.9.1.2] PROPOSED FOLLOW-UP: bob-plugins task_split vectors copy and JS twin must honor the optional "now" input (SP70+) — bob-cli-y6.11 closed before this landed; tests/fixtures/task_split/vectors.json now has SP70–SP74 with input.now (YYYY-MM-DDTHH:MM, absent = no minute), and the hand-copied plugins/bob-navigation-hotkeys/scripts/fixtures/task_split/ copy plus its runner must pass now as the birth minute or SP70–SP73 will fail there once recopied.

[2026-12-15T09:08:58Z · bob-cli-y6.9.1.2] split-keep-births done. plan_task_split and carry_req take birth: Option<NaiveDateTime> and stamp each new task line through task_instants::stamp_birth; bob task split samples bob_env::current_datetime() once per run (dry run and every live retry share it) and passes Some(now) with today = now.date(); the Close Card carry threads the capture draft's now (plan.rs -> plan_req_post_pass -> plan_req_write_pass -> plan_req_writes -> carry_req), no second clock. gkeep render derives (created date, birth minute) from the one parsed Keep instant in Bob's zone, seconds dropped; unparseable instant -> today's date with None. Vectors: SP1–SP69 byte-identical (JSON round-trip identical, diff is additions only); SP70–SP74 added (cursor, count sharing one minute, carried req branch with NOTES/moves unchanged, section bullets to ## Tasks, now on another day -> no companion); runner reads optional input.now; README schema + coverage row. Tests added: carry_req minute and other-day refusal, plan_req_writes Close Card minute (only the carried line gains a companion), gkeep render New York vs UTC day and unparseable instant, gkeep pull CLI in TZ=America/New_York, bob task split CLI live bytes, capture -k Close Card carry CLI (companion resolves via freshness lints). Updated gkeep render + gkeep_pull byte expectations. Docs: task-split.md §2/§6, task-requirements.md §6, gkeep.md rendering + examples, task-instants.md §Rollout bullet. just check exit 0 (15860 passed, 0 failed); just docs-check passed; epic-symbols none. No Cargo.toml/CHANGELOG edits. Commit type feat(tasks): without ! (no documented CLI/JSON output example changed).

## Dependencies

- **Depends on:** [bob-cli-y6.9.1.1](bob-cli-y6.9.1.1.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.9.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.2/README.md) | [bob-cli-y6.9.1.2](bob-cli-y6.9.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7751698`](https://github.com/bobs-org/bob-cli/commit/7751698e7ba49a475e16e3ea94e111246a030788) | feat(tasks): stamp Task Split, req carry, and Keep births with created\_at | [bob-cli-y6.9.1.2](bob-cli-y6.9.1.2.md) | 2026-12-15 04:09:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.9.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.9.1.land][2] | Need the child scope and notes | 2 |
| read-by | [agent:bob-cli-y6.land][3] | Need grandchild phase notes to confirm follow-up triage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
