# Bead: bob-cli-xg — capture-parse calls an orphaned line under a notebook header clean, or names the wrong error

[Bead Pages](../README.md) / bob-cli-xg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:15:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-p7][1] | Same orphaned_nested_bullet code, missing on the bob capture -f json side |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-p7/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-x9.4 (PROPOSED FOLLOW-UP note #1), reproduced and triaged by the bob-cli-x9 land agent. Predates that epic.

**Root cause.** The strict parser's `claim_list_notebook` skips ownerless items (`src/native/capture_language/notebook.rs`), so `bob capture` refuses with `orphaned_nested_bullet`. The editor's `editor_view_for_item` in the same file does not check for them when the list has any item, and reports the orphan as a normal note.

**Fix.** Have `editor_view_for_item` report `orphaned_nested_bullet` for an ownerless item in both cases below, so the editor and `bob capture` agree. bob-cli-p7 is the related gap on the `bob capture -f json` side.

---

\## Bug

- **Location:** `src/native/capture_language/notebook.rs editor_view_for_item
`

At e697024a with a notebook `python`:
- `@python` / `  - child` / `- a`: `capture-parse` reports two `notebook_note` items and no diagnostic; `bob capture` refuses with `orphaned_nested_bullet`.
- `@python` / `  - child`: `capture-parse` reports `notebook_holds_no_tasks`; `bob capture` refuses with `orphaned_nested_bullet`.


Bob Mac Capture shows a clean draft that then fails on submit, or names the wrong problem.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xg: capture-parse calls an orphaned line under a notebook header clean, or names the wrong error [ready]"]
```
