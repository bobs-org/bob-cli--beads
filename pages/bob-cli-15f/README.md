# Bead: bob-cli-15f — Paint TODO marks in Mac Capture's live preview cards and draft editor

[Bead Pages](../README.md) / bob-cli-15f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15e--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15e.md) · **Size:** large
**Created:** 2026-12-23 19:22:19 EST

## Description

Follow-up from `bob-cli-15e`, filed because its approved plan (`plan:202612/capture_agenda_todo_marks.md`, decision `previews = file`) asks for it.

`bob-cli-15e` makes the idle agenda of Bob Mac Capture paint task TODOs the way Obsidian does: a gold `TODO:` header, a warm italic body, and a gold count pill. Two other places in the same panel still show TODOs as plain text:

1. The live preview cards under the draft. A preview of a new task has no `task_blocks`, so there is no block text for Bob to send marks into.
2. The draft editor. It is colored from the spans in `capture-parse`, which has no TODO span.

Rules to keep from `bob-cli-15e`:
- Bob finds the TODOs and the app only paints them. Do not add a Swift detector.
- Reuse what is there: `src/native/task_todos/display.rs` in bob-cli (`NoteTodos`, `TodoMark`, `TodoPill`), and `CaptureTodoMark.swift`, `TodoMarkTone.swift` and `CaptureTodoPillView.swift` in bob-mac-capture.
- New JSON keys are optional and left out when empty. Offsets are half-open UTF-8 byte ranges.

Both places run on every keystroke, so bench their keystroke lanes before and after (`scripts/dev/bench_capture`), and keep the preview inside its 150 ms budget.

---

\## Feature proposal

Paint task TODOs in Bob Mac Capture's live preview cards and in its draft editor with the same look as the idle agenda and Obsidian. Bob needs to send new spans for both: one set for previews of new tasks, which have no `task_blocks`, and one in `capture-parse` for the draft.


The approved plan for `bob-cli-15e` covers only the idle agenda. Previews and the draft need new spans in two other contracts and a before-and-after bench of their keystroke lanes, so the reviewer chose to file them as one separate task.

## References

- [plan:202612/capture\_agenda\_todo\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_agenda_todo_marks.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15f: Paint TODO marks in Mac Capture's live preview cards and draft editor [open]"]
```
