# Bead: bob-cli-156 — The Vim cursor is drawn about 180 px off its line when a note with a Property Card first opens

[Bead Pages](../README.md) / bob-cli-156

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.land/README.md) · **Size:** large
**Created:** 2026-12-23 13:46:36 EST

## Description

Proposed by bob-cli-13q.1.7 (note 3), triaged by the bob-cli-13q.1 land agent. The cause is not known. A likely lead: the card changes the height above the line after CodeMirror measured it, and nothing asks the Vim cursor layer to measure again.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools, Property Card mount in Live Preview`

Open a note with a Property Card in Vim mode and move the cursor while the card is still mounting. The block cursor stays at the old height until the next move. Seen by bob-cli-13q.1.7 in a real Obsidian; not reproduced again by the land agent.

For a moment the cursor looks like it is on another line, so a quick edit can go to the wrong place.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-156: The Vim cursor is drawn about 180 px off its line when a note with a Property Card first opens [open]"]
```
