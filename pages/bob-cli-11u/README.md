# Bead: bob-cli-11u — Task-list capture silently discards unknown, unfinished and repeated item directives

[Bead Pages](../README.md) / bob-cli-11u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.cdx](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7f.cdx/README.md) · **Size:** small
**Created:** 2026-12-21 07:58:21 EST

## Description

\## Bug

- **Location:** `src/native/capture_language/item.rs parse_capture_item_with_sase around 876–937 and apply_directives near 2488`

At 12682e39a, in a scratch vault with bob.md containing ## Tasks, feed two lines (@bob then - Draft copy %xyz) on stdin to bob capture-parse -f json, then bob capture -n -d -f json. Parse reports unknown_directive. Both dry run and a real scratch capture succeed and save only Draft copy. A trailing bare % and repeated %n %n also succeed in dry run despite the editor need or duplicate_capture_marker. The ordinary one-line Draft copy @bob %xyz refuses. The list fast path takes resolve_item_scoped(...).ok(), loses Err after masking, then returns before ordinary validation. Propagate the item-scoped failure via item_scoped_error on list execution while preserving the specialized list diagnostics for valid directives such as a single %n. Cover both edges, escaped literals, and no write on a bad later bullet.

CLI paste or submit can silently strip user input and commit the entire list despite a parser error.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11u: Task-list capture silently discards unknown, unfinished and repeated item directives [open]"]
```
