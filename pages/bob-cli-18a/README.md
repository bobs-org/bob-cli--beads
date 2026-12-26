# Bead: bob-cli-18a — ^^ and (( link the same task twice in one Pomodoro: the duplicate check never matches another note

[Bead Pages](../README.md) / bob-cli-18a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-181--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-181.md) · **Size:** small
**Created:** 2026-12-26 17:16:23 EST

## Description

`taskWikilinkPomodoroAlreadyLinked` should refuse a second link to the same task in one
Pomodoro with "Already in this Pomodoro". It never does for a task in another note.

Root cause: it calls `this.resolveReferenceDestination(link.targetText, …)` with a string,
but the method expects a reference object and reads `reference.targetText`. The lookup text
is then empty, so the link resolves to the daily note itself and never matches the task's
note. The same string call at line 275 (the `^^` fallback when `source.destinationPath` is
missing) resolves to the daily note too.

The tests miss it because `makePomodoroRuntime` in
`scripts/test-block-id-prompt-task-wikilink-pomodoro.cjs` replaces
`resolveReferenceDestination` with a stub that accepts a string.

Fix: pass `{ targetText: … }` at both calls, and test through the real method, for example
with `scripts/today-links-harness.cjs`.

---

\## Bug

- **Location:** `bob-plugins plugins/block-id-prompt/src/129-plugin-task-wikilink-pomodoro.js:179 and :275`

In today's note, under an open Pomodoro that already holds [[cash#^t]], add a bullet [[cash#^^]] and pick ^t. The second link is written with the notice 'Linked under BUILD' instead of being refused with 'Already in this Pomodoro'.

A Pomodoro can hold the same Task Link twice; nothing is lost.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18a: ^^ and (( link the same task twice in one Pomodoro: the duplicate check never matches another note [open]"]
```
