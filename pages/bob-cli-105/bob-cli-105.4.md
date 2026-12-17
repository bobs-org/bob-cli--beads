# Bead: bob-cli-105.4 — Skip, Stop, and the pristine reopen reversal in the same planner

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.4` · **Size:** medium
**Created:** 2026-12-16 10:42:05 EST · **Closed:** 2026-12-16 16:23:38 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

lifecycle_planner: add the Skip (cancel plus spawn) and Stop (cancel plus series-ended log, no spawn) close kinds and plan_reopen_reversal. The reversal removes a pristine spawn and returns its recipe in one write, and leaves an edited spawn alone. Extend the vectors.

## Notes

[2026-12-16T20:33:36Z · bob-cli-105.4] PROPOSED FOLLOW-UP: docs-check generated drift on docs/develop/decisions.md — just docs-gen inserts the unrelated Task Card tags decision (bob-cli-106.2); it is already stale on the base tree vs sase memory, so this phase left that file unchanged

[2026-12-16T21:22:22Z · bob-cli-105.4] PROPOSED FOLLOW-UP: just check still fails 6 tests outside this phase (capture_language rewrite backslash literals; capture complete_task_types editor_lead_wire; completion deadline_override_keeps_working; two task_status_hooks sync fixtures) — they do not import task_recur

[2026-12-16T21:23:38Z · bob-cli-105.4] Skip/Stop close kinds and plan_reopen_reversal land in src/native/task_recur/spawn.rs. cargo test --lib task_recur (13) and the managed-log writer registry pass; spawn_vectors and lifecycle_vectors cover Skip, Stop, pristine reversal, edited spawn, unlinked mismatch, and Stop-without-spawn. cargo fmt --check and clippy --lib --tests with just-check gates pass. just docs-check fails only on pre-existing decisions.md drift (bob-cli-106.2). just check also failed 6 tests outside task_recur; recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [bob-cli-105.3](bob-cli-105.3.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-105.5](bob-cli-105.5.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-105.7](bob-cli-105.7.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.4/README.md) | [bob-cli-105.4](bob-cli-105.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2afb218`](https://github.com/bobs-org/bob-cli/commit/2afb2184fee00e191a5578d36139a98ee847cda4) | feat(task\_recur): add Skip, Stop, and pristine reopen reversal | [bob-cli-105.4](bob-cli-105.4.md) | 2026-12-16 16:25:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.4][1] | Need notes, design file, and whether earlier work already landed | 3 |
| read-by | [agent:bob-cli-105.5][2] | Need prior phase scope to avoid redo | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.5/README.md

<!-- sase:referenced-by:end -->
