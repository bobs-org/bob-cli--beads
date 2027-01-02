# Bead: bob-cli-1by.1.4 — sase-bob asks for the pick

[Bead Pages](../README.md) / [bob-cli-1by.1](bob-cli-1by.1.md) / bob-cli-1by.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.plan.md) · **Assignee:** `bob-cli-1by.1.4` · **Size:** medium
**Created:** 2027-01-01 18:56:56 EST · **Closed:** 2027-01-02 04:09:51 EST
**Plan:** [202701/waiting\_agents\_pick\_late.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202701/waiting_agents_pick_late.md)

## Description

dispatch: accept `@auto` in sase-bob and call `bob agents place` once a settled task has nothing left to wait for, before any reservation.

## Notes

[2027-01-02T09:09:34Z · bob-cli-1by.1.4] PROPOSED FOLLOW-UP: sase-bob holds a redo of an `@auto` task without saying why — a redo requested on a task whose SASE block says `sase @auto` is held as "task changed" until a person names a machine, because `bob agents place` only picks for lines that carry `#agent`. Either let place pick for a redo or show a clear row.

[2027-01-02T09:09:43Z · bob-cli-1by.1.4] For the turn-on phase (bob-cli-1by.1.7): this sase-bob needs a bob that has `bob agents place` (bob-cli a616bfe0b or later) on every machine first. An older bob makes the contract check report the missing command.

[2027-01-02T09:09:51Z · bob-cli-1by.1.4] sase-bob accepts @auto and calls bob agents place once a settled task has nothing left to wait for, before any reservation; capacity_pacing_excluded shows one steady row, other errors retry next tick. Scan, preview and status show 'Bob will pick a machine'. Docs updated. Verified: sase tool run check passed (5277 passed, 223 skipped, 93% coverage; the skips include the e2e suite, which needs a real bob). Ran e2e separately against a real debug bob in throwaway vaults: new test_machine_picks.py 6/6, covering all five Done-when cases, plus the existing fake-SASE e2e files and the crash suite, all passing. Not run: test_real_sase_* e2e files (need source-SASE env vars).

## Dependencies

- **Depends on:** [bob-cli-1by.1.3](bob-cli-1by.1.3.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [bob-cli-1by.1.7](bob-cli-1by.1.7.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1by.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.4/README.md) | [bob-cli-1by.1.4](bob-cli-1by.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1by.1.4][1] | Check for changes and notes before closing | 3 |
| read-by | [agent:bob-cli-1by.1.7][2] | Notes of earlier phases for turn-on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.7/README.md

<!-- sase:referenced-by:end -->
