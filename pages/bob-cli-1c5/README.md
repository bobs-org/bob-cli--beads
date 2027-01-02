# Bead: bob-cli-1c5 — Obsidian writes a sub-project target of ^prj into \[dependsOn::\], although the contract says it is never projected

[Bead Pages](../README.md) / bob-cli-1c5

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.land/README.md) · **Size:** small
**Created:** 2027-01-02 01:45:14 EST

## Description

Proposed by bob-cli-1bq.1.6 (note 2). The bob-cli-1bq.1 land agent confirmed it in the source, not in a running Obsidian.

docs/task-dependencies.md §13 says that a prerequisite of ^prj in the project itself or in any descendant note stays on the line and is never projected into [dependsOn::]. projectResolvedTargets leaves out only the project's own note and its idea note, so a target in a sub-project is projected. bob task reconcile should repair the field on its next run, so the wrong state lasts up to 15 minutes.

**Fix.** Leave out every note of the project's subtree, as src/native/project_dependencies does.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/216-project-dependency-stage.js:311 (projectResolvedTargets)`

In a project with a sub-project, use Depends on for ^prj and choose a task of the sub-project. The line gets the link and a [dependsOn::] value; bob leaves the value out.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c5: Obsidian writes a sub-project target of ^prj into [dependsOn::], although the contract says it is never projected [open]"]
```
