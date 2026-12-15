# Bead: bob-cli-6x — Docs describe the canceled bob-cli-6t project pull-in as shipped behavior

[Bead Pages](../README.md) / bob-cli-6x

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6u.land` · **Size:** small
**Created:** 2026-10-12 18:01:40 EDT · **Closed:** 2026-10-13 01:51:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-6t][1] | The canceled epic whose contract text the docs still present as shipped |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6t/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `docs/task-dependencies.md §12.10-§12.11; README.md; docs/projects.md; docs/plan.md; docs/capture.md`

Epic bob-cli-6t ("Pull an emptied project's ^prj task in as a successor link") was canceled at 2026-10-12T14:51Z, after only its contract phase landed (ec7251e, 6t.1). Its code (task_complete/project_pull_in.rs, `project_empty`/`hide_removed`/`trigger` fields, cycler 088-successor-project.js) never landed. `rg -n 'project_empty|hide_removed' src/` is empty.

The docs still describe the pull-in in the present tense as shipped behavior:
- README.md ~814-816
- docs/projects.md ~160-162
- docs/plan.md ~597
- docs/capture.md ~3444-3446 and ~3478-3482
- docs/task-dependencies.md §12.1 (~787), §12.2 (~810, ~834), §12.5–12.6, §12.10 / §12.11 PP1–PP24, and the §13.4 sentence naming §12.10 as "the one path that makes ^prj Next"
- the code comment at src/native/task_complete/project_close.rs:111-112 ("§12.10 pull-in verdicts")

Bob-cli-6u (the ^prj line model) kept and ported this text at a coordination note's request, so the text is current with the line model, but no code implements it.


Agents and Bryan reading the docs will expect a close gesture to link and promote an emptied project's ^prj, but nothing does. Either mark the pull-in sections as a pending contract (not shipped) until 6t is re-planned, or remove them and leave them to the re-plan.

## Notes

[2026-10-13T03:48:15Z · bob-cli-74.1] bob-cli-74 contract phase: docs/task-dependencies.md §12.10 reconciled with sync surface predicate (dated recount, plannability, marker-line SUBOPEN, SCHED); PP25-PP28 added. This epic implements §12.10; rollout closes 6x.

[2026-10-13T05:51:01Z · bob-cli-74.6] §12.10 is now implemented. bob-cli eb03584 (contract), 5fc27f0 (shared surface helper + planner), 309e98a (! and =x pull-in, JSON/human rows); bob-plugins 9e05379 (task-status-cycler 1.35.0) and 00f3e8f (bob-navigation-hotkeys 2.28.0). Rollout bob-cli-74.6 verified a live pull-in on a vault copy: trigger=project_empty, link [[sase_agent_history#^prj]], hide_removed=true, then bob projects sync --dry-run named no event for that project.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6x: Docs describe the canceled bob-cli-6t project pull-in as shipped behavior [closed]"]
```
