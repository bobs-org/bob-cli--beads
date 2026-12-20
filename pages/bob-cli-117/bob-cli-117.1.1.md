# Bead: bob-cli-117.1.1 — sase: agent-safe private task-image import

[Bead Pages](../README.md) / [bob-cli-117.1](bob-cli-117.1.md) / bob-cli-117.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1p1--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1p1.md) · **Assignee:** `bob-cli-117.1.1` · **Size:** small
**Created:** 2026-12-20 08:37:21 EST · **Closed:** 2026-12-20 09:45:01 EST
**Plan:** [202612/claim\_private\_image\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/claim_private_image_mirror.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-119][1] | Phase note 3 reported the generated size index drift during SASE validation. |
| related | [bead:bob-cli-11b][2] | Resolving the external references in phase note 2 exposed these unrelated stopwatch symbols. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-119/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11b/README.md

<!-- sase:links:end -->

## Description

agent-private-import: In the sase repo, add a supported `prepare_agent_task_image_import` entrypoint that imports one verified task image into the destination's private attachment stores only, gated by the existing core attachment audience decision, so an agent process can mirror task images without the trusted-host table.

## Notes

[2026-12-20T14:10:51Z · bob-cli-117.1.1] Verified: prepare_agent_task_image_import is private-only and uses attachment_audience_decision; host path still refuses agents. Focused tests (24) passed. just fix green. epic-symbols for 117.1.1 empty (re-keyed to bob-cli-117.1.2). Closing after sase tool run check via prepared host completion.

[2026-12-20T14:44:43Z · bob-cli-117.1.1] PROPOSED FOLLOW-UP: sase `_lint-symvision` fails on this external checkout because `sase/repos/linked/sase-bob` is missing, so URI pragmas for BeadBindingError/bind_turn_bead/launch_proc_status cannot resolve — identical on clean HEAD; not caused by prepare_agent_task_image_import.

[2026-12-20T14:44:49Z · bob-cli-117.1.1] PROPOSED FOLLOW-UP: `just validate` fails `init memory --check` (sase/memory/README.md +2 −2) in this external sase clone — this phase did not touch memory files.

[2026-12-20T14:45:01Z · bob-cli-117.1.1] Added prepare_agent_task_image_import: private-only agent path uses attachment_audience_decision; host path still refuses agents. just fix green; fmt/ruff/mypy green; test-scoped 3271 passed 1 skipped. epic-symbols for 117.1.1 empty. sase tool run check fails identically on clean HEAD at _lint-symvision (missing linked sase-bob for URI pragmas).

## Dependencies

- **Blocks:** [bob-cli-117.1.2](bob-cli-117.1.2.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-117.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.1/README.md) | [bob-cli-117.1.1](bob-cli-117.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-117.1.1][1] | Need notes and remaining work on this phase | 2 |
| read-by | [agent:bob-cli-117.1.2][2] | Need predecessor phase outcome so we do not redo landed work | 1 |
| read-by | [agent:research.7d.cdx][3] | Confirm dependency status immediately before snapshotting the independent report | 1 |
| read-by | [agent:research.7d.gem][4] | Inspect completed phase 1 of bob-cli-117.1 to avoid conflicts | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.gem/README.md

<!-- sase:referenced-by:end -->
