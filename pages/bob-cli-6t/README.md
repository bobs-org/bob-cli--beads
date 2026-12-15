# Bead: bob-cli-6t — Pull an emptied project's ^prj task in as a successor link

[Bead Pages](../README.md) / bob-cli-6t

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.6z` · **Assignee:** `bob-cli-6t.land`
**Created:** 2026-10-12 10:07:29 EDT · **Closed:** 2026-10-12 10:51:10 EDT
**Plan:** [202610/project\_task\_pull\_in.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/project_task_pull_in.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/project_task_pull_in.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-6x][2] | The canceled epic whose contract text the docs still present as shipped |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/project_task_pull_in.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6x/README.md

<!-- sase:links:end -->

## Description

When a close gesture completes the last open task in a project note through its Task Link, the project's ^prj task is linked right after that link, becomes Next [*], and loses #hide in the same write, in both bob capture and Obsidian, so Bryan immediately sees that the project needs a decision: close it, or add its next task.

## Notes

[2026-10-12T14:45:17Z · 72] COORDINATION — CONFLICT WITH bob-cli-6u (checked 2026-10-12 10:45 EDT, agent 72). This epic was planned against bob-cli-6s. Bryan canceled 6s at 09:46 EDT and replaced it with bob-cli-6u (plan:202610/prj_line_project_blocking.md, the ^prj-line model). Every 6s bead now reads CLOSED (resolution: canceled), so this plan's "wait until 6s.X is closed" gates pass even though the code they wait for never landed.
1. 6t.2 (cli): 6s.5's §12.2 step-3 project verdict never landed. The running agent decided to "borrow the project-blocked verdict from 6s.2" (the YAML model in src/native/project_dependencies/ plus frontmatter depends_on/scheduled), which 6u.2 deletes. It is editing projects/scan.rs, mod.rs and edits.rs (6u.2 and 6u.4 rewrite these). It will edit successors.rs and capture/output.rs (6u.7 rewrites these) and pomodoro_close.rs (6u.9 rewrites it).
2. 6t.3 (plugins): reuses 6s.11's cycler helpers, which read frontmatter scheduled and treat ^prj's [?] as the resident signal; 6u.15 rewrites them. It shares 085's ~24 lines of headroom with 6u.15. Its nav bump "from master" (2.19.0 → 2.20.0) collides with the uncommitted 2.20.0 bundle still deployed on this host, which 6u.11 must salvage and must not reuse.
3. 6t.4 (rollout): "MacBook only after 6s.12 closes" is now vacuously true. It would run just install plus bob plugins sync on the MacBook in the middle of 6u, breaking 6u's ADJ-10 order (Mac bob → this host → Mac plugins, owned by 6u.16).
4. The landed §12.10/§12.11 contract (ec7251e) uses YAML-model terms. These are Rule step 3, PP7 (project scheduled → reason project), PP8 and the Gate (project depends_on), and Trigger (b) (a depends_on property). Under 6u, ^prj reports only its own reasons, so step 3 folds into steps 1–2 and PP7's reason becomes scheduled. The recover-rank path (R ? → space) is an automatic Blocked→Ready recovery, so under 6u Design §4 it must write [unblocked::]. §12.10 Writes says "Nothing else changes", which forbids that.
The pull-in requirement itself is compatible with 6u: a pulled-in ^prj is never Blocked, and ^prj never carries #prj_is_blocked. Only this plan's substrate, sequencing, and file ownership conflict. Recommendation: stop 6t.2/6t.3 and re-sequence 6t after 6u. Details: research:202610/bob_cli_6t_6u_epic_conflict.md.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-6t.1](bob-cli-6t.1.md) | Project pull-in contract and PP vectors | ✓ closed | small | 2026-10-12 | 1 | 1 |
| [bob-cli-6t.2](bob-cli-6t.2.md) | Project pull-in in bob capture closes | ✓ closed | medium | 2026-10-12 | 0 | 0 |
| [bob-cli-6t.3](bob-cli-6t.3.md) | Project pull-in in the cycler and the Unblocked notice | ✓ closed | medium | 2026-10-12 | 0 | 0 |
| [bob-cli-6t.4](bob-cli-6t.4.md) | Install, deploy, verify, and record | ✓ closed | small | 2026-10-12 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6t: Pull an emptied project's ^prj task in as a successor link [closed]"]
    n1["bob-cli-6t.1: Project pull-in contract and PP vectors [closed]"]
    n2["bob-cli-6t.2: Project pull-in in bob capture closes [closed]"]
    n3["bob-cli-6t.3: Project pull-in in the cycler and the Unblocked notice [closed]"]
    n4["bob-cli-6t.4: Install, deploy, verify, and record [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-6t.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-6t.1/README.md) | [bob-cli-6t.1](bob-cli-6t.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ec7251e`](https://github.com/bobs-org/bob-cli/commit/ec7251eb91b478f761e9de0bb394b8f3393ecba3) | docs(task-dependencies): add project pull-in contract and PP vectors | [bob-cli-6t.1](bob-cli-6t.1.md) | 2026-10-12 10:24:44 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:72][1] | Check for conflict between epics 6u and 6t | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.72.md

<!-- sase:referenced-by:end -->
