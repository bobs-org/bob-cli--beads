# Bead: bob-cli-sd.5.1.4 — Prove capture moving-close invariants and update its docs

[Bead Pages](../README.md) / [bob-cli-sd.5.1](bob-cli-sd.5.1.md) / bob-cli-sd.5.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.md) · **Assignee:** `bob-cli-sd.5.1.4` · **Size:** medium
**Created:** 2026-12-01 07:08:53 EST · **Closed:** 2026-12-01 10:21:59 EST
**Plan:** [202612/capture\_moving\_closes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_moving_closes.md)

## Description

acceptance: add end-to-end coverage for vault cases A-E, staged chains and fan-out, all six invariants, legacy parity, and guarded failure behavior; update only capture implementation documentation and provide evidence to the land agent.

## Notes

[2026-12-01T15:21:59Z · bob-cli-sd.5.1.4--2] Closed by explicit `sase stitch create -B close` after create_commit landed 125ba7fc ("test(capture): prove moving-close invariants"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-sd.5.1.4` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-sd.5.1.1](bob-cli-sd.5.1.1.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sd.5.1.2](bob-cli-sd.5.1.2.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sd.5.1.3](bob-cli-sd.5.1.3.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.5.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.1.4.md) | [bob-cli-sd.5.1.4](bob-cli-sd.5.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`125ba7f`](https://github.com/bobs-org/bob-cli/commit/125ba7fce9e8f9f6eae184b8a85ab3939c7d1b66) | test(capture): prove moving-close invariants | [bob-cli-sd.5.1.4](bob-cli-sd.5.1.4.md) | 2026-12-01 10:21:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.5.1.4--2][1] | Need the assigned phase scope and completion criteria before host finalization | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.1.4.md

<!-- sase:referenced-by:end -->
