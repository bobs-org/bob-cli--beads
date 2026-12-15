# Bead: bob-cli-ux.3 — Reconcile, archive, Gmail, and move guards

[Bead Pages](../README.md) / [bob-cli-ux](README.md) / bob-cli-ux.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.3` · **Size:** medium
**Created:** 2026-12-06 09:02:25 EST · **Closed:** 2026-12-06 10:51:44 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

## Description

guards: Reconcile holds the residents of a project whose cascade is still pending. Archive skips rows that still carry an untouched cascade entry. Gmail reopen refuses a task canceled with a project that stays closed. bob task move refuses to move tasks into a closed project. Update the matching docs.

## Notes

[2026-12-06T15:51:44Z · bob-cli-ux.3] Reconcile freezes pending-cascade residents and non-terminal descendants; archive skips pristine cascade rows; Gmail permanently refuses [-] rows whose named ^prj is not open; bob task move refuses closed ^prj destinations. PDT4/PDB4, task-archive, gmail Reopen, and task-move docs updated. just check and just docs-check passed; no leftover --epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-ux.1](bob-cli-ux.1.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.9](bob-cli-ux.9.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ux.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.3/README.md) | [bob-cli-ux.3](bob-cli-ux.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`73676be`](https://github.com/bobs-org/bob-cli/commit/73676be1dff19169cd91d49252e16efc8f3b77d4) | feat(project-cancel): hold reconcile, archive, gmail, and move while cascade is pending | [bob-cli-ux.3](bob-cli-ux.3.md) | 2026-12-06 10:52:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.3][1] | Need the phase scope, design file, notes, and epic DECISIONS | 2 |
| read-by | [agent:bob-cli-ux.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md

<!-- sase:referenced-by:end -->
