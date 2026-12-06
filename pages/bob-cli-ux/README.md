# Bead: bob-cli-ux — Project cancel takes its work

[Bead Pages](../README.md) / bob-cli-ux

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.land`
**Created:** 2026-12-06 09:02:25 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/project_cancel_takes_its_work.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md

<!-- sase:links:end -->

## Description

Canceling a project's ^prj cancels every open task in its note and its open sub-projects in the same gesture, and each task says why. Reopening the project brings that work back exactly as it was, with no Bob log left behind, unless you have since given a task your own reason.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-ux.1](bob-cli-ux.1.md) | Cascade and restore planner | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [bob-cli-ux.2](bob-cli-ux.2.md) | bob projects sync cascades and restores | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-ux.3](bob-cli-ux.3.md) | Reconcile, archive, Gmail, and move guards | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-ux.4](bob-cli-ux.4.md) | bob projects cancel and reopen | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-ux.5](bob-cli-ux.5.md) | Rust cancel writers settle projects | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-ux.6](bob-cli-ux.6.md) | Ledger-tools project lifecycle API | ✓ closed | small | 2026-12-06 | 1 | 1 |
| [bob-cli-ux.7](bob-cli-ux.7.md) | Task Card project cancel | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-ux.8](bob-cli-ux.8.md) | Cycler project cancel and reopen | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-ux.9](bob-cli-ux.9.md) | Rehearsal, docs pass, and live verification | ◐ in_progress | small | 2026-12-06 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ux: Project cancel takes its work [in_progress]"]
    n1["bob-cli-ux.1: Cascade and restore planner [closed]"]
    n2["bob-cli-ux.2: bob projects sync cascades and restores [closed]"]
    n3["bob-cli-ux.3: Reconcile, archive, Gmail, and move guards [closed]"]
    n4["bob-cli-ux.4: bob projects cancel and reopen [closed]"]
    n5["bob-cli-ux.5: Rust cancel writers settle projects [closed]"]
    n6["bob-cli-ux.6: Ledger-tools project lifecycle API [closed]"]
    n7["bob-cli-ux.7: Task Card project cancel [closed]"]
    n8["bob-cli-ux.8: Cycler project cancel and reopen [closed]"]
    n9["bob-cli-ux.9: Rehearsal, docs pass, and live verification [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n9
    n4 -.-> n6
    n5 -.-> n8
    n5 -.-> n9
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n9
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ux.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ux.1.md) | [bob-cli-ux.1](bob-cli-ux.1.md) | 2 |
| [bbugyi200.athena.bob-cli-ux.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ux.2.md) | [bob-cli-ux.2](bob-cli-ux.2.md) | 1 |
| [bbugyi200.athena.bob-cli-ux.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.3/README.md) | [bob-cli-ux.3](bob-cli-ux.3.md) | 1 |
| [bbugyi200.athena.bob-cli-ux.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.4/README.md) | [bob-cli-ux.4](bob-cli-ux.4.md) | 1 |
| [bbugyi200.athena.bob-cli-ux.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.5/README.md) | [bob-cli-ux.5](bob-cli-ux.5.md) | 1 |
| [bbugyi200.athena.bob-cli-ux.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.6/README.md) | [bob-cli-ux.6](bob-cli-ux.6.md) | 1 |
| [bbugyi200.athena.bob-cli-ux.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.7/README.md) | [bob-cli-ux.7](bob-cli-ux.7.md) | 1 |
| [bbugyi200.athena.bob-cli-ux.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.8/README.md) | [bob-cli-ux.8](bob-cli-ux.8.md) | 1 |
| [bbugyi200.athena.bob-cli-ux.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.9/README.md) | [bob-cli-ux.9](bob-cli-ux.9.md) | 0 |
| [bbugyi200.athena.bob-cli-ux.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md) | [bob-cli-ux](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cbd6817`](https://github.com/bobs-org/bob-cli/commit/cbd68179a9db663247f88efb10faf61fda5b0187) | feat(project-cancel): add cascade and restore planner | [bob-cli-ux.1](bob-cli-ux.1.md) | 2026-12-06 09:39:55 EST |
| bob-cli | [`e9183a1`](https://github.com/bobs-org/bob-cli/commit/e9183a1120ddbe7e6a89bc52f15c1253bc2deec9) | fix(project-cancel): satisfy strict clippy lints | [bob-cli-ux.1](bob-cli-ux.1.md) | 2026-12-06 10:06:19 EST |
| bob-cli | [`73676be`](https://github.com/bobs-org/bob-cli/commit/73676be1dff19169cd91d49252e16efc8f3b77d4) | feat(project-cancel): hold reconcile, archive, gmail, and move while cascade is pending | [bob-cli-ux.3](bob-cli-ux.3.md) | 2026-12-06 10:52:48 EST |
| bob-cli | [`e2e9705`](https://github.com/bobs-org/bob-cli/commit/e2e9705a45884862f9e88ddd65c5bf55165bed03) | feat(projects)!: cancel a project's open work with it | [bob-cli-ux.2](bob-cli-ux.2.md) | 2026-12-06 11:23:38 EST |
| bob-cli | [`55c2f49`](https://github.com/bobs-org/bob-cli/commit/55c2f49f6a8bd460238c685a3b91e840cb7d8f35) | feat!: make project cancellation take its work | [bob-cli-ux.5](bob-cli-ux.5.md) | 2026-12-06 12:34:13 EST |
| bob-cli | [`b0cf3ef`](https://github.com/bobs-org/bob-cli/commit/b0cf3efb4d90c7e80c40e5242dc39f79298e17ee) | feat(projects): add cancel and reopen commands with guarded sync transaction | [bob-cli-ux.4](bob-cli-ux.4.md) | 2026-12-06 12:55:30 EST |
| bob-plugins | [`bob-plugins@abd6ffa`](https://github.com/bobs-org/bob-plugins/commit/abd6ffa92943d071b73fd60b330db21d7c380a83) | feat(ledger-tools): add project lifecycle API | [bob-cli-ux.6](bob-cli-ux.6.md) | 2026-12-06 13:15:20 EST |
| bob-plugins | [`bob-plugins@11195e7`](https://github.com/bobs-org/bob-plugins/commit/11195e7a3796cfc271a21a614eba76553a2ef5db) | feat(task-status-cycler): route ^prj cancel/reopen through bob's project lifecycle | [bob-cli-ux.8](bob-cli-ux.8.md) | 2026-12-06 13:41:47 EST |
| bob-plugins | [`bob-plugins@e98fe2d`](https://github.com/bobs-org/bob-plugins/commit/e98fe2db7a89fa6dff96b52e2c836e63fdd85631) | feat(bob-navigation-hotkeys): cascade Task Card project cancel through bob | [bob-cli-ux.7](bob-cli-ux.7.md) | 2026-12-06 13:54:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.3][1] | Need parent epic notes, design, and remaining phase context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.3/README.md

<!-- sase:referenced-by:end -->
