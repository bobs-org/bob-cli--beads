# Bead: bob-cli-rz.2 — open\_up\_to grammar and the per-session default latch

[Bead Pages](../README.md) / [bob-cli-rz](README.md) / bob-cli-rz.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hs](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hs.md) · **Assignee:** `bob-cli-rz.2` · **Size:** medium
**Created:** 2026-11-29 06:21:05 EST · **Closed:** 2026-11-29 07:05:17 EST
**Plan:** [202611/cabinet\_count\_thresholds.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_count_thresholds.md)

## Description

thresholds: the `cabinets:` loader parses `{ open_up_to: N }` into tagged rule descriptors and evaluates only the most-specific matching rule against the painted count. A latch keyed by config fingerprint keeps an automatic default stable for the whole session. Count is passed at both IsOpen sites. Covers the boundary, precedence, and latch tests, the cabinets.md grammar docs, and the bob-cli configuration reference row.

## Notes

[2026-11-29T12:05:17Z · bob-cli-rz.2--1] Verified full bob-plugins npm test: 10,507 passed, 0 failed, 4 skipped; all 28 performance checks passed (exit 0). bob plugins sync succeeded and deployed bob-ledger-tools v1.178.0. epic-symbols check reported no remaining entries.

## Dependencies

- **Depends on:** [bob-cli-rz.1](bob-cli-rz.1.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [bob-cli-rz.3](bob-cli-rz.3.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-rz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.2.md) | [bob-cli-rz.2](bob-cli-rz.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`921a6f2`](https://github.com/bobs-org/bob-cli/commit/921a6f2626e34ea7257e01e7a4655d58785d9823) | docs(config): document cabinet threshold defaults | [bob-cli-rz.2](bob-cli-rz.2.md) | 2026-11-29 07:06:27 EST |
| bob-plugins | [`bob-plugins@68bed1f`](https://github.com/bobs-org/bob-plugins/commit/68bed1f53cf4a43864395658fbba39d85c0b25bc) | feat(cabinets): support count thresholds and session latches | [bob-cli-rz.2](bob-cli-rz.2.md) | 2026-11-29 07:06:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-rz.2--1][1] | Need phase scope, design file, and prior work notes before completing this phase | 1 |
| read-by | [agent:bob-cli-rz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.land.md

<!-- sase:referenced-by:end -->
