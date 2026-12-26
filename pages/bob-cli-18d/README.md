# Bead: bob-cli-18d — Note PDFs drop an authored topic heading that holds only lanes

[Bead Pages](../README.md) / bob-cli-18d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md) · **Size:** medium
**Created:** 2026-12-26 17:47:47 EST

## Description

Proposed by bob-cli-16k.1.6 (note #1) and confirmed by the bob-cli-16k.1 land agent by reading the code at bob-cli a86803d0d. The epic did not touch the rule, and it ignores lane titles, so the old `Next & In Progress` heading does the same.

**Root cause.** The note snapshot has only three heading levels (`HeadingLevel` in `note_snapshot/view.rs`), so `###` and `####` both become H3. `prune_bob_blocks` in `note_snapshot/transclusion.rs` removes a heading with no visible content before the next heading of the same or a higher rank. For a topic whose first content is a lane heading, that range is empty.

**Fix.** Keep the source heading depth for this comparison, or treat a lane heading below a topic as content of that topic. Check that a topic that really is empty is still removed. A topic with a Ready task of its own already keeps its heading.

---

\## Bug

- **Location:** `src/native/highlights_ref/note_snapshot/transclusion.rs, prune_bob_blocks`

Print a note whose ## Tasks has "### Kitchen" followed at once by "#### Next" (or "#### Next & In Progress") and a task. The PDF has no Kitchen heading, and the task stays under the lane.

The printed page no longer says which topic those tasks belong to.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18d: Note PDFs drop an authored topic heading that holds only lanes [open]"]
```
