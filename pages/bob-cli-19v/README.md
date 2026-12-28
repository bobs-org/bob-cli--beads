# Bead: bob-cli-19v — bob query returns a list item's parent as an index, not a line number

[Bead Pages](../README.md) / bob-cli-19v

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.kellys\_mbp.bob-cli-19t](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.kellys_mbp.bob-cli-19t/README.md) · **Size:** small
**Created:** 2026-12-28 18:32:56 EST

## Description

The native engine sets each list item's `parent` to its index in the parsed item list, while `line` is a file line number. In Dataview, `parent` is the line number of the item above. The two values agree only when a note has no frontmatter, blank lines, headings, or other non-list lines before the parent.

Root cause: `markdown_lists` stores `parent` as a draft index (`stack.last()`), and `list_object` in `src/native/dataview/index.rs` (about line 1033) writes that index out as the value. It should write `drafts[parent].line`.

Found while joining managed lines to their tasks for bob-cli-19t: 1,429 of 1,890 joins failed. Reading `children` instead works.

---

\## Bug

- **Location:** `src/native/dataview/index.rs: markdown_lists and list_object`

In a scratch vault, write a note with a task and a nested bullet, a blank line, then a second task and a nested bullet. Run: bob query -b VAULT --format json -q 'TABLE L.line AS line, L.parent AS up FROM "par" FLATTEN file.lists AS L'. The last bullet is on line 4 and its parent task on line 3, but parent reads 2.

Dataview queries that join on parent match the wrong item or none, with no warning.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19v: bob query returns a list item's parent as an index, not a line number [ready]"]
```
