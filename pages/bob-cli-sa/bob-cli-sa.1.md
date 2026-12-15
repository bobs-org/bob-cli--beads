# Bead: bob-cli-sa.1 — Ladder resolver, heading memory, and two listener/keycap fixes

[Bead Pages](../README.md) / [bob-cli-sa](README.md) / bob-cli-sa.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6x.linker.w0` · **Assignee:** `bob-cli-sa.1` · **Size:** medium
**Created:** 2026-11-30 12:36:39 EST · **Closed:** 2026-11-30 12:59:50 EST
**Plan:** [202611/cabinet\_minus\_zero\_dash\_ladder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_minus_zero_dash_ladder.md)

## Description

ladder-model: add the pure `--` resolver, the session heading memory with its settle overlay, and the ladder snapshot as an unwired, exhaustively tested fragment; fix the pick's workspace-listener leak and temporal cards' missing keyLive.

## Notes

[2026-11-30T17:59:50Z · bob-cli-sa.1] Ladder model landed in bob-plugins: new 240wo resolver/snapshot/memory fragment with exports, workspace offref leak fix, temporal keyLive threading. Verified: new cabinets-ladder suite (10 tests) passes, full test:unit 10653 pass/0 fail, build:check and docs inventory clean, bob plugins sync deployed bob-ledger-tools.

## Dependencies

- **Blocks:** [bob-cli-sa.2](bob-cli-sa.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sa.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sa.1/README.md) | [bob-cli-sa.1](bob-cli-sa.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@87f352b`](https://github.com/bobs-org/bob-plugins/commit/87f352b5bb58036a31153607bb607e59c3443467) | feat(ledger-tools): add cabinet ladder resolver with settle overlay and tests | [bob-cli-sa.1](bob-cli-sa.1.md) | 2026-11-30 13:04:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sa.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-sa.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md

<!-- sase:referenced-by:end -->
