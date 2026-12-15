# Bead: bob-cli-xj — capture-parse ignores a &, \*, or ~ marker at the start of a task-list bullet

[Bead Pages](../README.md) / bob-cli-xj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:15:51 EST

## Description

Proposed by bob-cli-x9.5 (PROPOSED FOLLOW-UP note #1), reproduced and triaged by the bob-cli-x9 land agent. Predates that epic (same on a3a3be09).

**Root cause.** `parse_editor_list_item` (`src/native/capture_language/editor_parse.rs`) parses the bullet line with `leading = false`, while execution extracts its modifiers with `leading = true` (`src/native/capture_language/item.rs`). A `&`, `*`, or `~` at the start of a task-list bullet is therefore plain text to the editor and a real modifier to `bob capture`. Trailing markers and child lines already agree since 46e6f9bf.

**Fix.** Parse the bullet line with the same leading rule execution uses, then check the spans, needs, `dependencies`, and completion for `&`, `*`, `~`, and `~~`. Section lists must keep reporting `dependency_unsupported_target`. `decisions:capture-keystrokes-have-latency-budgets` applies.

---

\## Bug

- **Location:** `src/native/capture_language/editor_parse.rs parse_editor_list_item
`

At e697024a:
- `@work` / `- &wo task one`: `capture-parse` reports needs `[]`, no span, and body `&wo task one`; `bob capture` refuses it as an incomplete prerequisite.
- `@work` / `- &work:wo task one`: `capture-parse` lists no dependency and keeps `&work:wo` in the body; `bob capture` writes the dependency.
- `@work` / `- task one &wo` correctly reports `task_dependency`.


The preview shows the marker as task text, and no picker opens on it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xj: capture-parse ignores a &, *, or ~ marker at the start of a task-list bullet [ready]"]
```
