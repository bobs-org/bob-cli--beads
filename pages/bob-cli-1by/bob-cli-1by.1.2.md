# Bead: bob-cli-1by.1.2 — Teach bob to read @auto

[Bead Pages](../README.md) / [bob-cli-1by.1](bob-cli-1by.1.md) / bob-cli-1by.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.plan.md) · **Assignee:** `bob-cli-1by.1.2` · **Size:** medium
**Created:** 2027-01-01 18:56:55 EST · **Closed:** 2027-01-02 00:36:14 EST
**Plan:** [202701/waiting\_agents\_pick\_late.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202701/waiting_agents_pick_late.md)

## Description

contract: report `auto: true` for a stored `sase @auto`, give it its own sentences and mark, and stop the start preview from skipping tasks with an open TODO.

## Notes

[2027-01-02T05:30:16Z · bob-cli-1by.1.2] For phase pill (bob-cli-1by.1.5): besides AW32 in tests/fixtures/agent_waits/vectors.json, tests/fixtures/task_link_marks/vectors.json gained TM16-TM18 (the neutral @auto mark). Copy both files to bob-plugins.

[2027-01-02T05:34:20Z · bob-cli-1by.1.2] Verified: sase tool run check passed (run ca72d4612a10529a5c6725d74abf3a66: fmt, clippy, all tests); just docs-check passed. AW32 covers @auto waiting, blocked, both and free; earlier vectors are unchanged, and records without @auto omit the auto key.

[2027-01-02T05:36:14Z · bob-cli-1by.1.2] Closed by explicit `sase stitch create -B close` after create_commit landed f55191d26 ("feat(agents): read `sase @auto` as a machine that is not picked yet"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-1by.1.2` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-1by.1.1](bob-cli-1by.1.1.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [bob-cli-1by.1.3](bob-cli-1by.1.3.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [bob-cli-1by.1.5](bob-cli-1by.1.5.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1by.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.2/README.md) | [bob-cli-1by.1.2](bob-cli-1by.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f55191d`](https://github.com/bobs-org/bob-cli/commit/f55191d264bf390bc7e917dea9a3806943f50e8c) | feat(agents): read \`sase @auto\` as a machine that is not picked yet | [bob-cli-1by.1.2](bob-cli-1by.1.2.md) | 2027-01-02 00:35:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1by.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-1by.1.5][2] | What bob sends for @auto, which the plugins must draw | 1 |
| read-by | [agent:bob-cli-1by.1.7][3] | Notes of earlier phases for turn-on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.7/README.md

<!-- sase:referenced-by:end -->
