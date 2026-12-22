# Bead: bob-cli-12k — A new project under a blocked parent drops its :id Task Links without saying so

[Bead Pages](../README.md) / bob-cli-12k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.land/README.md) · **Size:** small
**Created:** 2026-12-22 05:45:45 EST

## Description

\## Bug

- **Location:** ``src/native/capture/project_note.rs` `plan_project_note_item`: `project_link_guard` is set only for `project_blocked`, while `offer_blocked` also covers `inherited_blocked`
`

In a scratch vault, give `work.md` the project line
`- [?] #task Work project #prj_is_blocked [created::2026-12-01] ^prj`, then run:

\```sh
bob capture --dry-run -f json -- 'Plan trip @work^trip@
- Pack bags :pack'
\```

The new `^prj` and `^pack` are both saved Blocked, which is right. But `:pack` asked for a
Task Link in today's Pomodoros and got none, and nothing says so: `link_guard` is null,
`task_links` is `[]`, `task_link_guards` is absent, and there is no warning. A project
that is itself scheduled in the future does report `not linked (project scheduled …)`.
The build before epic bob-cli-11x.8.1 (57ac0b61b) behaves the same.


Anyone who adds a sub-project under a blocked project and marks a task with `:id` loses
the link without being told, in the preview and after saving.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12k: A new project under a blocked parent drops its :id Task Links without saying so [open]"]
```
