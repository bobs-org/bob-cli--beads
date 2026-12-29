# Bead: bob-cli-1a2 — A digit route scope like @4 stops working when a directive follows it

[Bead Pages](../README.md) / bob-cli-1a2

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19p--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19p.md) · **Size:** large
**Created:** 2026-12-29 09:18:57 EST

## Description

A digit route scope (`@4`) is recognised only as the first or last word of the item's parent line. An inline `%sase:` recipe is cut off first, so `Fix sink @4 %sase:mac Do it` works, but any other directive after the scope turns it off. The digit then reads as the name of a note.

`bob capture-complete` offers no scoped rows, and `bob capture-parse` accepts the draft as finished, so a capture would write to a new note `4.md`.

The rule is deliberate today, and parse and completion share it, so changing it is a grammar decision: directives and type markers are transparent to ordinary trailing routes, and the question is whether they should be to a scope as well. Settle that first, then change both readers through the shared function and update docs/capture.md.

Found while implementing bob-cli-19p, whose plan put it out of scope.

---

\## Bug

- **Location:** `src/native/capture_language/draft.rs: route_scope_tokens_for_item_with_sase`

With digit 4 configured as a route scope, run `bob capture-complete -c 11 -f json -- "Fix sink @4 %p1"`: context is route with 0 rows and no route_scope. Without ` %p1`, or with ` %sase:mac Do it` in its place, it returns the 41 scoped rows. `bob capture -d -f json -- "Fix sink @4 %p1"` plans a write to 4.md.

Typing a scope before a priority, tag or other directive shows no menu, and submitting creates a stray note named after the digit.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1a2: A digit route scope like @4 stops working when a directive follows it [open]"]
```
