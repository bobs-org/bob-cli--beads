# Bead: bob-cli-15z — capture-parse accepts an escaped \`\\\>\` transfer in an area list that bob capture refuses

[Bead Pages](../README.md) / bob-cli-15z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 16:46:23 EST

## Description

Proposed by bob-cli-152.1.1 (note #1), reproduced and triaged by the bob-cli-152.1 land agent on bob-cli 6eaea565c (grammar 63), 2026-12-24. Older than that epic, which only made `>` accept more notes.

A list under an area or project header is read differently by the two parsers when a bullet starts with an escaped transfer. Lists under a notebook or record header already agree. `bob-cli-xj` is another gap between the same two parsers for list bullets; check both together.

---

\## Bug

- **Location:** `src/native/capture_language/editor_parse.rs (area and project list bullets)`

Draft: `@work`, then on the next line `- @dev+noodle \> look`. `bob capture --dry-run` refuses it with `list_bullet_marker`. `bob capture-parse` reports mode `task` with no diagnostics.

The panel offers to capture a draft that fails on Return.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15z: capture-parse accepts an escaped `\\&gt;` transfer in an area list that bob capture refuses [open]"]
```
