# Bead: bob-cli-19c — Plugin moves and splits do not refresh summary\_digest when they rewrite a link in a summary

[Bead Pages](../README.md) / bob-cli-19c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-18w.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.land/README.md) · **Size:** medium
**Created:** 2026-12-28 00:40:03 EST

## Description

Proposed by `bob-cli-18w.1.2` (note #3). Found by reading both sides, not reproduced.

When Bob rewrites a link inside the summary of a daily or period note, it also
recomputes `summary_digest` (`carry_rewrite_digests`). The plugin writers do not:
nothing in `plugins/bob-navigation-hotkeys/src` mentions `summary_digest`, although
`rewriteTaskMoveBlockLinks` repairs links in every note. The land agent confirmed that
with a search on bob-plugins `8cf85786`.

An untouched draft summary would then look edited by hand. Reproduce it first.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/250-task-move.js; compare bob-cli carry_rewrite_digests`

Not reproduced yet. Give a daily note a draft summary that links to a task, move or split that task from Obsidian so the link changes, then check whether summary_digest still matches the summary.

A draft summary nobody touched would look edited by hand.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19c: Plugin moves and splits do not refresh summary_digest when they rewrite a link in a summary [open]"]
```
