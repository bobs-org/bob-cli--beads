# Bead: bob-cli-1by.1.3 — bob agents place and its queue change

[Bead Pages](../README.md) / [bob-cli-1by.1](bob-cli-1by.1.md) / bob-cli-1by.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.plan.md) · **Assignee:** `bob-cli-1by.1.3` · **Size:** medium
**Created:** 2027-01-01 18:56:56 EST · **Closed:** 2027-01-02 03:12:07 EST
**Plan:** [202701/waiting\_agents\_pick\_late.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202701/waiting_agents_pick_late.md)

## Description

place: add the command that picks a machine for a released `@auto` task and the `place_task` note-queue change that carries the name to the vault.

## Notes

[2027-01-02T08:11:58Z · bob-cli-1by.1.3] PROPOSED FOLLOW-UP: tests/cli/stats_tallies.rs depends on the machine timezone — reports_match_the_fixtures_the_plugin_copies compares period-open.json, whose as_of carries the local UTC offset. It passes on apollo and with TZ=UTC, and always fails on athena (America/New_York: -05:00 instead of +00:00), so `sase tool run check` is red there. The test came with 0d121336d and is unrelated to this phase; pin TZ in the fixture.

[2027-01-02T08:12:07Z · bob-cli-1by.1.3] Added `bob agents place` and the `place_task` v1 queue change, with docs, completion and catalog entries. Verified with `sase tool run check` on athena against this exact tree (apollo's low-memory guard killed the library test compile there): fmt and clippy clean; library 11945 passed, 0 failed; CLI 6389 passed, 1 failed; every other suite passed. The one failure is stats_tallies::reports_match_the_fixtures_the_plugin_copies, which needs a UTC machine: it passes on that same binary with TZ=UTC (see PROPOSED FOLLOW-UP). `just docs-check` passes. The plan's done-when cases each have a test: every refusal and the pacing-off fallback; two tasks released together go to different machines; a name typed while a pick is queued stays; a note edited elsewhere still gets the name; a server whose enrolled machine lacks place_task writes nothing; a held task with an open TODO gets a machine once released.

## Dependencies

- **Depends on:** [bob-cli-1by.1.2](bob-cli-1by.1.2.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [bob-cli-1by.1.4](bob-cli-1by.1.4.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [bob-cli-1by.1.6](bob-cli-1by.1.6.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1by.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.3/README.md) | [bob-cli-1by.1.3](bob-cli-1by.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a616bfe`](https://github.com/bobs-org/bob-cli/commit/a616bfe0b04165deff18c6b2ca8d8fbb4b904920) | feat(agents): pick the machine of a waiting task with bob agents place | [bob-cli-1by.1.3](bob-cli-1by.1.3.md) | 2027-01-02 03:13:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1by.1.3][1] | Checking for changes before closing | 2 |
| read-by | [agent:bob-cli-1by.1.4][2] | what place shipped | 1 |
| read-by | [agent:bob-cli-1by.1.7][3] | Notes of earlier phases for turn-on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.7/README.md

<!-- sase:referenced-by:end -->
