# Bead: bob-cli-13m.1.2 — Save immutable clips outside the vault

[Bead Pages](../README.md) / [bob-cli-13m.1](bob-cli-13m.1.md) / bob-cli-13m.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.md) · **Assignee:** `bob-cli-13m.1.2` · **Size:** medium
**Created:** 2026-12-22 14:48:44 EST · **Closed:** 2026-12-22 16:43:46 EST
**Plan:** [202612/capture\_clip\_modifiers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md)

## Description

pin-store: share clip classification and build the private store with attachment checks, retention and tests.

## Notes

[2026-12-22T21:43:36Z · bob-cli-13m.1.2] For pinned-clips and expand-now: the store is src/native/capture_clip/pins.rs. ClipPinName::parse is the exact token-name shape; ClipPinStore::open().load(name) reads one pin; plan_pin_with_reservations plans a site through the live planners and refuses changed sources or a wrong `!`; PinContents::of_current / of_history plus ClipPinStore::save(contents, now, draft) create one. ClipPinError::Plan carries the normal ClipPlanError (keep its code); every other variant is clip_pin_unavailable. When wiring it: drop the allow(dead_code) on `mod pins` in capture_clip.rs, re-export what you use, and delete the sentence "No capture spelling saves or reads one yet" under Saved clips in docs/capture.md. pinned_at is the file time of the last save (use it for "Pinned 2:02 PM"); created_at is the first save.

[2026-12-22T21:43:46Z · bob-cli-13m.1.2] Added the private saved-clip store (src/native/capture_clip/pins.rs) and split clip classification from destination planning, shared by live clips and pins. Nothing calls the store yet, so no capture lane opens it and grammar stays at 55; live %c planning is reorganized only, and no latency bench was run for that reason. Verified on the final source: cargo fmt and just lint clean; full workspace tests pass (17,269 passed, 0 failed, 6 ignored); just docs-check and just check-scripts pass. 21 new unit tests use private temporary state and a fixed clock: permissions, 12 concurrent writers, name conflicts, interrupted and full-disk writes, busy lock, damaged files, newer schema, 201 recent pins, 30-day aging, a retained draft, oversized files refused before hashing, same-size screenshot replacement, moved and reclassified sources, and plans identical to the live clip in every shape. Storage, lifetime and clearing are documented under Saved clips in docs/capture.md.

## Dependencies

- **Depends on:** [bob-cli-13m.1.1](bob-cli-13m.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13m.1.3](bob-cli-13m.1.3.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13m.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.2/README.md) | [bob-cli-13m.1.2](bob-cli-13m.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`07495a3`](https://github.com/bobs-org/bob-cli/commit/07495a37ef5bb1303dd000535bb7ae6ac06f0b8c) | feat(capture): add a private store for saved clips | [bob-cli-13m.1.2](bob-cli-13m.1.2.md) | 2026-12-22 16:45:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13m.1.2][1] | Check phase notes and state before closing | 2 |
| read-by | [agent:bob-cli-13m.1.3][2] | What the store phase landed and noted | 2 |
| read-by | [agent:bob-cli-13m.1.4][3] | Avoid duplicate follow-up notes before closing .1.4 | 3 |
| read-by | [agent:bob-cli-13m.1.7][4] | Evidence commits and verified behavior for the decision record | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.7/README.md

<!-- sase:referenced-by:end -->
