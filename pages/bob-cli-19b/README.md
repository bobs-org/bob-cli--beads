# Bead: bob-cli-19b — Promoting a row deletes bracketed fields inside its inline code

[Bead Pages](../README.md) / bob-cli-19b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-18w.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 00:39:53 EST

## Description

Proposed by `bob-cli-18w.1.6` (note #1), reproduced by the `bob-cli-18w.1` land agent.

`bob task split` removes bracketed fields from the row it promotes, even inside inline
code. The words are lost, and demoting the task cannot bring them back.
`docs/task-demote.md` section 4 states this as a limit.

The phase also reports that a row with `#task` in inline code leaves a `[>]` row whose
link text holds `#task`. Tasks reads that row as a task, so demoting answers
`demote_no_home`. I did not test that part.

Fix: skip inline code when removing fields, as `task_words` in
`src/native/task_demote/row.rs` does. Update the split vectors and the plugin twin.

---

\## Bug

- **Location:** `src/native/task_split/plan.rs (SPLIT_INLINE_FIELD_RE)`

Under a task ^ship in db.md put the requirement 'Write `[priority:: high]` down' and run 'bob task split -o -n 1 db:ship'. The new task reads 'Write `` down'.

Words in inline code are lost when a row becomes a task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19b: Promoting a row deletes bracketed fields inside its inline code [open]"]
```
