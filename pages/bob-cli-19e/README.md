# Bead: bob-cli-19e — bob templates check passes a template with an unfinished agent TODO or a home note that does not exist

[Bead Pages](../README.md) / bob-cli-19e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-18s.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 10:05:16 EST

## Description

`bob templates check` calls two kinds of template fine that do not work when you use them. Found by bob-cli-18s.1.2 (note 2) and bob-cli-18s.1.3 (note 1).

1. **An unfinished `TODO:` in a task that starts an agent.** `add` refuses it with `agent_todo_confirmation_required` and writes nothing. `check`, `list`, the Ctrl+T card and the chip all offer the template as ready.
2. **A home note that does not exist.** Capture creates a missing note, so a misspelled `@@gtd_dialy` passes `check`, its tasks always look missing, and `add` writes them to a new file.

Suggested: report the first as a problem and the second as a warning, both with the draft line. Reuse `task_todos` for the first (`capture_draft` in `src/native/capture/own_draft.rs` already asks it) and `Notes` in `src/native/task_templates/lookup.rs` for the second. Update the code table in `docs/task-templates.md`.

---

\## Bug

- **Location:** `src/native/task_templates/mod.rs`

Give an #agent task of a template a TODO: line, or name @@gtd_dialy as its home. bob templates check exits 0 for both.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19e: bob templates check passes a template with an unfinished agent TODO or a home note that does not exist [open]"]
```
