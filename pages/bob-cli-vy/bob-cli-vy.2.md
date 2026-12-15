# Bead: bob-cli-vy.2 — Bob Mac Capture binds Command-Shift-Return to submit and copy

[Bead Pages](../README.md) / [bob-cli-vy](README.md) / bob-cli-vy.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.i5` · **Assignee:** `bob-cli-vy.2` · **Size:** medium
**Created:** 2026-12-08 11:02:18 EST
**Plan:** [202612/capture\_copy\_task\_text.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_copy_task_text.md)

## Description

mac-copy-key: route Command-Shift-Return to a capability-gated submit with copy intent that survives choice cards, then write bob's copy_text strings to the pasteboard, with docs, tests, and macOS CI.

## Notes

[2026-12-08T22:28:34Z · bob-cli-vy.2--9] All five gates passed: Scripts/docs-check.sh, Athena just portable-check, Mac Scripts/bundle.sh, Mac Scripts/typecheck-tests.sh, and Scripts/macos-ci-check (CI run 48170080395, snapshot e1a02f16a1bec37458a9335e501208d55f988f6d).

## Dependencies

- **Depends on:** [bob-cli-vy.1](bob-cli-vy.1.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vy.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vy.2.md) | [bob-cli-vy.2](bob-cli-vy.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`982ae29`](https://github.com/bobs-org/bob-cli/commit/982ae298aacb8bf229265f8264507dfcc1dffc14) | docs(mac-capture): link copy task text reference | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 13:27:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vy.2--1][1] | Need the assigned phase scope, design file, and prior work notes before finishing verification | 1 |
| read-by | [agent:bob-cli-vy.2--2][1] | Review assigned phase scope, prior notes, and completion criteria after verification failure | 1 |
| read-by | [agent:bob-cli-vy.2--4][1] | Check phase scope and remaining symbols before completing its required gates | 1 |
| read-by | [agent:bob-cli-vy.land--1][2] | Re-read the Mac acceptance phase evidence and follow-up state before closeout | 1 |
| read-by | [agent:bob-cli-vy.land--2][2] | Recheck the closed Mac phase requirements and CI obligation before epic closeout | 1 |
| read-by | [agent:bob-cli-vy.land--3][2] | Verify phase 2 CI and copy-intent acceptance items for copy-text closeout | 1 |
| read-by | [agent:bob-cli-vy.land--4][2] | Need to verify phase-2 requirements and prior acceptance notes before epic closeout | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vy.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vy.land.md

<!-- sase:referenced-by:end -->
