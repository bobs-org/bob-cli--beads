# Bead: bob-cli-1c6 — The & picker lets a project's ^prj choose the project's own tasks, which capture then refuses

[Bead Pages](../README.md) / bob-cli-1c6

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.land/README.md) · **Size:** small
**Created:** 2027-01-02 01:45:39 EST

## Description

Proposed by bob-cli-1bq.1.3 (note 3) and reproduced by the bob-cli-1bq.1 land agent with bob 0.11.0+6.gd46e723.

bob capture-complete for '@proj+prj &' disables only ^prj itself ('the dependent task itself'). Tasks in the project's note and in its idea note are offered as if they worked. Saving the capture is refused, because a project may not wait for its own tasks. The rows for the project's own note were like this before idea notes; the rows from the idea note follow the same path.

**Fix.** Give these rows a disabled_reason, as the * picker does in the other direction. ProjectContext::for_notes and resident_files in src/native/project_dependencies already know which notes count.

---

\## Bug

- **Location:** `src/native/capture_dependency_tasks.rs (candidates for & on an existing ^prj)`

Make proj.md with ^prj and a second task, then run: printf '@proj+prj &' | bob capture-complete -c 11 -f json. The second task has disabled_reason null.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c6: The & picker lets a project's ^prj choose the project's own tasks, which capture then refuses [open]"]
```
