# Bead: bob-cli-sd.7 — Mac Capture presents moving closes

[Bead Pages](../README.md) / [bob-cli-sd](README.md) / bob-cli-sd.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.7` · **Size:** small
**Created:** 2026-11-30 13:04:36 EST · **Closed:** 2026-12-01 12:36:11 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

mac: decode moves_dependents and dependents rows tolerantly, add the moves-dependents capsule and badge, render bob's moved and stayed rows and submit-hint suffix, regenerate fixtures from a real bob, and gate on macOS CI.

## Notes

[2026-12-01T17:36:11Z · bob-cli-sd.7--1] Mac Capture presents moving closes: decode moves_dependents/dependents (moved/stayed/target), capsule and badge with arrow.turn.down.right, preview rows/tints, submit suffix. just portable-check 2976 tests 0 failures 1 skipped; just docs-check passed; Scripts/macos-ci-check throwaway-branch run 46697801150 SHA 30b4de5847b88d1db06d365b1a819467a63fda1f green (macOS 26 SwiftPM required checks passed). epic-symbols clean. Parent epic left open.

## Dependencies

- **Blocks:** [bob-cli-sd.10](bob-cli-sd.10.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.5](bob-cli-sd.5.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.7.md) | [bob-cli-sd.7](bob-cli-sd.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@6f8df66`](https://github.com/bobs-org/bob-mac-capture/commit/6f8df6687afb2368c20274ae5ac90c6d529c2312) | feat(capture): present moving closes in the Mac panel | [bob-cli-sd.7](bob-cli-sd.7.md) | 2026-12-01 12:38:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.7--1][1] | Need phase scope and current status after macos-ci-check | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.7.md

<!-- sase:referenced-by:end -->
