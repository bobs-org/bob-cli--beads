# Bead: bob-cli-t3 — capture-parse and the % menu stay silent on %f/%o in a multi-note existing-task item that capture refuses uncoded

[Bead Pages](../README.md) / bob-cli-t3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-sr.land` · **Size:** small
**Created:** 2026-12-02 15:34:44 EST

## Description

Proposed by bob-cli-sr.6 (note #3, PROPOSED FOLLOW-UP), triaged by the bob-cli-sr land agent.

\## Bug

`%f` / `%o` on the header of a multi-note existing-task item (`@route+id %f` / `- a`)
refuse at dry-run and commit but `capture-parse` reports no diagnostic, and the `%` menu
keeps the row enabled. The execution refusal is also uncoded (`code: null`).

Repro on master 159f5c36 (fixture vault with `bob.md` holding `^gap-time`):

- `bob capture-parse -f json -- $'@bob+gap-time %f\n- a'` → no error diagnostics.
- `bob capture --dry-run -f json -- $'@bob+gap-time %f\n- a'` → `ok:false`, `code:null`,
  "`%f` marks a new task fresh; this item edits an existing task — press Alt+F on it in Obsidian".
- Same for `%o` ("`%o` tags a new task off-clock; this item edits an existing task — edit the task line to add #off").

\## Root cause

`src/native/capture_language/editor_parse.rs` (~line 8030, the `multi_note_marker`
diagnostic block) only emits refusals for `seen.schedule` and `seen.priority`.
`drawer_bullet::multi_note_marker_message` (execution) already returns the `%f`
(`directive::fresh_existing_task_error`) and `%o` (`directive::off_clock_existing_task_error`)
sentences, but the editor never mirrors them and execution never attaches a code.

\## Fix

Emit the same coded diagnostic (`multi_note_marker` or a fresh/off-clock specific code)
in the editor for `%f`/`%o`, thread the same code through the execution error, and pin
menu/parse/dry-run/commit agreement with a CLI test. Not a `%c` issue, so it sits outside
epic bob-cli-sr's scope.

---

\## Bug

- **Location:** `src/native/capture_language/editor_parse.rs multi_note_marker diagnostic block; drawer_bullet::multi_note_marker_message`

bob capture-parse -f json -- $'@bob+gap-time %f\n- a' reports no error while bob capture --dry-run refuses with code null (same for %o)

Editors and Bob Mac Capture show the draft as valid until submit; the refusal carries no code

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t3: capture-parse and the % menu stay silent on %f/%o in a multi-note existing-task item that capture refuses uncoded [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.grk][1] | Verify remaining small/medium product-bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
