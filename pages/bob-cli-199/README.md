# Bead: bob-cli-199 — Moving a task leaves links behind that spell its block ID in another case

[Bead Pages](../README.md) / bob-cli-199

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-18w.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.land/README.md) · **Size:** medium
**Created:** 2026-12-28 00:39:32 EST

## Description

Proposed by `bob-cli-18w.1.1` (note #3) and `bob-cli-18w.1.2` (note #1), reproduced by the
`bob-cli-18w.1` land agent.

Obsidian opens `[[a#^qa]]` and `[[a#^QA]]` as one link. Since `6dd8bd9e7` Bob treats the
two spellings as one ID when it looks for a clash. Link repair still looks a moved ID up
by its exact spelling, so a link in the other case keeps pointing at the old note.

The plugins have the same gap: `rewriteTaskMoveBlockLinks` (`250-task-move.js`) and the
backlink lookup for project promotion. `bob-cli-18w.1.2` saw it with `planSplitBullets`.
Split, archive and demote use the same Rust lookup, but only move was tested.

Fix both languages together, with one shared vector.

---

\## Bug

- **Location:** `src/native/collect_done/link_repair.rs; bob-plugins plugins/bob-navigation-hotkeys/src/250-task-move.js (rewriteTaskMoveBlockLinks)`

In a scratch vault with area notes a.md ('- [ ] #task One ^QA') and b.md, and l.md holding '[[a#^qa]] [[a#^QA]]', run 'bob task move -o -b QA a b'. l.md becomes '[[a#^qa]] [[b#^QA]]'.

The link in the other case opens the old note, where the task no longer is.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-199: Moving a task leaves links behind that spell its block ID in another case [open]"]
```
