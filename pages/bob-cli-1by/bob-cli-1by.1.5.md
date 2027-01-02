# Bead: bob-cli-1by.1.5 — A calm @auto pill in Obsidian

[Bead Pages](../README.md) / [bob-cli-1by.1](bob-cli-1by.1.md) / bob-cli-1by.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.plan.md) · **Assignee:** `bob-cli-1by.1.5` · **Size:** medium
**Created:** 2027-01-01 18:56:57 EST · **Closed:** 2027-01-02 01:25:12 EST
**Plan:** [202701/waiting\_agents\_pick\_late.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202701/waiting_agents_pick_late.md)

## Description

pill: draw `@auto` as a muted dashed pill everywhere the plugins show a task's machine, fix the twin start check, and deploy the plugins.

## Notes

[2027-01-02T06:24:39Z · bob-cli-1by.1.5] For phase dispatch (bob-cli-1by.1.4) and turn-on (bob-cli-1by.1.7): the Task Card accepts an @auto task from a non-default machine only if `sase bob preview` reports arming.allowed for it. Today _arming_refusals in sase-bob commands.py returns early when machine.known is false, which @auto keeps, so it must let auto through as well as scan.py.

[2027-01-02T06:24:50Z · bob-cli-1by.1.5] PROPOSED FOLLOW-UP: five bob-plugins unit tests fail on a clean tree since the new year — "day rollover" in test-ledger-tools-{albums,notebooks,projects}-data.cjs and two close-badge tests in test-navigation-prose-task-band.cjs; same five failures on base 98f5f9b7.

[2027-01-02T06:25:01Z · bob-cli-1by.1.5] PROPOSED FOLLOW-UP: bob-plugins test-ledger-tools-task-tags.cjs fallback fixture is out of date — bob now describes #agent as "Hand to a SASE agent · links it into today", the fixture still says "Ask Bob to hand this task to a SASE agent"; with a cold bob-cli build the test times out after 300 s instead.

[2027-01-02T06:25:12Z · bob-cli-1by.1.5] Verified: the auto kind is identical in all three pill copies and tested in each; AW32 and TM16-TM18 vectors copied from bob-cli and passing; agentWaitsCanStart ignores open TODOs. Chromium light and dark renders show a named machine, @auto and an unknown one side by side on links, capsules, opener rows, recipe card and Task Card (lowest measured contrast, links and capsules, 4.68:1). validate and docs:check pass. Unit suite: 6 failures, 5 identical on the clean base and 1 stale tags fixture (see notes). Perf suite: timing budgets exceeded under load ~16, with failures in the same two files on the clean base. Real-Obsidian e2e not run: xvfb-run is not installed on apollo. Deployed with bob plugins sync; main.js and styles.css match the vault. 142p needed no change: it names machines of runs, which always have one.

## Dependencies

- **Depends on:** [bob-cli-1by.1.2](bob-cli-1by.1.2.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [bob-cli-1by.1.7](bob-cli-1by.1.7.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1by.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.5/README.md) | [bob-cli-1by.1.5](bob-cli-1by.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@41aa2a8`](https://github.com/bobs-org/bob-plugins/commit/41aa2a8c6ceee79d0521ee3909ea5de366ec2a8a) | feat(agents): show \`@auto\` as a calm pill until Bob picks a machine | [bob-cli-1by.1.5](bob-cli-1by.1.5.md) | 2027-01-02 01:26:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1by.1.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-1by.1.7][2] | Notes of earlier phases for turn-on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.7/README.md

<!-- sase:referenced-by:end -->
