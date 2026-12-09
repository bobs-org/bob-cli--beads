# Bead: bob-cli-vy.2 — Bob Mac Capture binds Command-Shift-Return to submit and copy

[Bead Pages](../README.md) / [bob-cli-vy](README.md) / bob-cli-vy.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.i5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.i5.md) · **Assignee:** `bob-cli-vy.2` · **Size:** medium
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
| [bbugyi200.apollo.bob-cli-vy.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vy.2.md) | [bob-cli-vy.2](bob-cli-vy.2.md) | 5 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`982ae29`](https://github.com/bobs-org/bob-cli/commit/982ae298aacb8bf229265f8264507dfcc1dffc14) | docs(mac-capture): link copy task text reference | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 13:27:35 EST |
| bob-mac-capture | [`bob-mac-capture@06f4d01`](https://github.com/bobs-org/bob-mac-capture/commit/06f4d0174757e1f0c014313a9e5f0afc7ad43558) | feat(capture): add copy task text submit action | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 13:28:10 EST |
| bob-mac-capture | [`bob-mac-capture@6dcdd97`](https://github.com/bobs-org/bob-mac-capture/commit/6dcdd9728b8cac9392b95456657c12eee1fd0d97) | fix(capture): correct copy-text test argument order | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 13:43:51 EST |
| bob-mac-capture | [`bob-mac-capture@bbe281f`](https://github.com/bobs-org/bob-mac-capture/commit/bbe281f624b923b58ae7940dde6ce258b0eab199) | fix(mac-capture): make copy text sequence test discoverable | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 14:05:54 EST |
| bob-mac-capture | [`bob-mac-capture@0052e88`](https://github.com/bobs-org/bob-mac-capture/commit/0052e88aeafef13c91a82123aa1b84bb5a1650ca) | test(mac-capture): fix async helper in test closure | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 15:09:25 EST |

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

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vy.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vy.land.md

<!-- sase:referenced-by:end -->
