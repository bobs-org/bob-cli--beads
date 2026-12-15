# Bead: bob-cli-xh — A route scope typed on a list header above bullets opens an empty menu

[Bead Pages](../README.md) / bob-cli-xh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** medium
**Created:** 2026-12-12 20:15:38 EST

## Description

Proposed by bob-cli-x9.4 (PROPOSED FOLLOW-UP note #2), reproduced and triaged by the bob-cli-x9 land agent. Predates that epic (same on 9a68035d).

With `capture.route_scopes` configured, a scope typed on a header that already has bullets below it opens an empty menu. An unscoped route on the same header completes normally, so only scopes are affected.

**Likely cause** (from the phase, not traced further): the header line lies outside every list item's range, and scope resolution looks the scope up through the item that contains the caret.

**Fix.** Resolve the scope from the list header when the caret is in `header_range`. Cover every scope kind, with one and several bullets below, and keep `auto_apply` safe: a checkbox row below the header must still block expansion to a notebook.

---

\## Bug

- **Location:** `bob capture-complete route_scope resolution on a list header (src/native/capture_complete/)
`

At e697024a with `capture.route_scopes: {2: notebook, 7: area}` and caret 4:
- `@2py` returns the `python` row and a `route_scope` object.
- `@2py` / `- a note` returns context `route`, `candidates: []`, and no `route_scope`. `@7de` / `- a note` does the same.
- `@py` / `- a note` (no scope, caret 3) returns the `python` row.


Changing the destination of a list that is already typed cannot use scopes; the menu looks broken.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xh: A route scope typed on a list header above bullets opens an empty menu [ready]"]
```
