# Bead: bob-cli-sd.5.1.3 — Add note-local moving-close completion estimates

[Bead Pages](../README.md) / [bob-cli-sd.5.1](bob-cli-sd.5.1.md) / bob-cli-sd.5.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.md) · **Assignee:** `bob-cli-sd.5.1.3` · **Size:** small
**Created:** 2026-12-01 07:08:53 EST
**Plan:** [202612/capture\_moving\_closes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_moving_closes.md)

## Description

estimate: add optional dependents_estimate and the bob-authored consequence suffix to cancel and complete completion verdicts using only the source BLOCKS line.

## Notes

[2026-12-01T12:25:33Z · bob-cli-sd.5.1.3] Implemented note-local dependents_estimate on relation_cancel/relation_complete from S's accepted BLOCKS line minus T. Suffix · ⛓ moves {k} dependent(s) to “{T}” only on actionable closes with k>=1. Typed moving label only; hidden labels still estimate; inverse/nonmoving omit the field. Verified: cargo test --lib -- capture_complete::tests::relations capture_complete::cancel::estimate_copy_tests (31 passed). No --epic-symbol leftovers.

## Dependencies

- **Blocks:** [bob-cli-sd.5.1.4](bob-cli-sd.5.1.4.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.5.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.1.3.md) | [bob-cli-sd.5.1.3](bob-cli-sd.5.1.3.md) | 0 |
