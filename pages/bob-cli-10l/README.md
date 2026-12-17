# Bead: bob-cli-10l — Stage-1 % directive menu omits task directives on @route+id items that already carry a %o tag

[Bead Pages](../README.md) / bob-cli-10l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1nq](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1nq/README.md) · **Size:** small
**Created:** 2026-12-17 11:13:01 EST

## Description

Exact root cause: `selects_existing_task` in `src/native/capture_complete/directives.rs:691-708` matches `EditorMode::TaskToggle | EditorMode::PomodoroLink | EditorMode::TaskDependency` on both `item.mode` and `marker.mode`, omitting `EditorMode::TaskTag` (added in grammar 51, commit d2d5da217). Adding `EditorMode::TaskTag` there (and verifying `%f/%s/%z/%p` still refuse appropriately while `%o` stays enabled) restores Stage-1 `%` menu parity with multi-tag new tasks.

---

\## Bug

- **Location:** `src/native/capture_complete/directives.rs:691-708 (selects_existing_task)`

Run `bob capture-complete -f json -c 16 -- '@bob+a %o:hide %'` vs `bob capture-complete -f json -c 8 -- '@bob+a %'` (or `'Walk the dog %o:hide %'`). With an existing `%o:hide` on `@bob+a`, `candidate_item(request, "")` parses as `EditorMode::TaskTag`, which `selects_existing_task` does not match (it only matches `TaskToggle | PomodoroLink | TaskDependency`), so `is_task_directive_target` returns false and the menu returns only `%c`, `%n`, `%t` instead of including the `%o` Tag row.

Users adding a second tag via `%` on an existing-task `@route+id %o:<tag>` edit do not see the `%o` Tag directive in the Stage-1 menu (though typing `%o:` directly still opens the TAGS menu).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10l: Stage-1 % directive menu omits task directives on @route+id items that already carry a %o tag [open]"]
```
