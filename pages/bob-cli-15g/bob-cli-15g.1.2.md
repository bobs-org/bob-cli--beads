# Bead: bob-cli-15g.1.2 — Show the real launch time

[Bead Pages](../README.md) / [bob-cli-15g.1](bob-cli-15g.1.md) / bob-cli-15g.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.2` · **Size:** small
**Created:** 2026-12-23 21:07:32 EST · **Closed:** 2026-12-23 22:20:58 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

## Description

times: fix bob-cli-139 in sase-bob so launched_at is read as New York time, not UTC.

## Notes

[2026-12-24T03:20:58Z · bob-cli-15g.1.2] Fixed bob-cli-139 in sase-bob: _rfc3339 (src/bob_sase/harvest.py) now reads a 14-digit artifact timestamp as America/New_York and returns UTC; every other form is unchanged. The repeated hour is read as the first of the two, and notes already written keep their old times (both stated in docs/dispatch.md). Tests cover standard and daylight time, both sides of each 2026 clock change, the repeated hour, the other forms, the launched_at a research note receives, and the pending-question comparison; 12 of them fail on the old code and all pass now. sase tool run check on sase source 0.19.0: ruff, format and mypy clean, 2340 passed, 14 failed, 36 errors. The 14 failures are identical on the clean base 654edd4 and tracked by bob-cli-126 (8) and bob-cli-132 (6). The 36 errors came from my venv having no sase launcher; with it restored both files pass (102 passed). Not deployed here: hosts pick it up when bob-cli-15g.1.9 updates sase-bob. bob-cli-139 is left open for the land agent.

## Dependencies

- **Blocks:** [bob-cli-15g.1.9](bob-cli-15g.1.9.md) ◐ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.2/README.md) | [bob-cli-15g.1.2](bob-cli-15g.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-15g.1.7][2] | Need earlier phases' notes and follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md

<!-- sase:referenced-by:end -->
