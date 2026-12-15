# Bead: bob-cli-wp — Task transplant rewrites moved LINKED FROM entries without re-sorting, leaving a reconcile canonicalization

[Bead Pages](../README.md) / bob-cli-wp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.land.md) · **Size:** small
**Created:** 2026-12-10 13:03:14 EST

## Description

Proposed by bob-cli-wa.9 (verify phase, note #6) and triaged by the bob-cli-wa land agent.

`task_move::transplant::repair_moved_fragment` (src/native/task_move/transplant.rs) is shared by `bob task move`, task merge, task split, and reparent archive. When a moved fragment carries a `🪢 LINKED FROM:` line whose same-note entries (`[[#^id]]`) become cross-note entries (`[[note#^id]]`) after the move, the helper rewrites each link in place but never re-sorts the line. The result is a valid but non-canonical LINKED FROM line, so the next `bob task reconcile` reports a `canonicalized` LINKED FROM update the move should already have settled.

The books epic hit exactly this in classic-book promotion and fixed it locally with `canonicalize_linked_from_lines` in src/native/highlights_ref/overwrite/book.rs (commit 126810c0), which parses each accepted non-canonical LINKED FROM line with `task_relations::parse::parse_linked_from_line` and re-renders it through `format_linked_from_line`. The same gap is expected in `bob task move` and the other transplant callers but has not been reproduced there.

Fix: reproduce with `bob task move` first; then lift the canonicalizer into a shared task_relations (or transplant) helper, call it from `repair_moved_fragment`, and switch overwrite/book.rs to the shared helper.

---

\## Bug

- **Location:** `src/native/task_move/transplant.rs::repair_moved_fragment`

In a scratch vault, give task A in note n1 a LINKED FROM line with two same-note entries that sort differently once qualified (for example `[[#^zeta]]` and `[[other#^alpha]]`), move A to note n2 with `bob task move`, then run `bob task reconcile --dry-run -f json`: a non-empty LINKED FROM canonicalization update means the move left the line non-canonical.


A move leaves the vault unsettled until the next reconcile, which then reports a spurious canonicalized update; it breaks born-settled/no-op reconcile expectations after moves.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wp: Task transplant rewrites moved LINKED FROM entries without re-sorting, leaving a reconcile canonicalization [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.cdx][1] | Check whether narrower data-structure defects should outrank remaining candidates | 1 |
| read-by | [agent:research.6i.grk][2] | Verify remaining small/medium product-bug candidates | 1 |
| read-by | [agent:research.6i.mus][3] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
