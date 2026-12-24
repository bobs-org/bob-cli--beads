# Bead: bob-cli-167 — A \`\>\` transfer typed as a single list bullet is filed as text

[Bead Pages](../README.md) / bob-cli-167

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 16:48:31 EST

## Description

Proposed by bob-cli-152.1.7 (note #1), reproduced and triaged by the bob-cli-152.1 land agent on bob-cli 6eaea565c (grammar 63), 2026-12-24. Older than that epic, which only made `>` accept more notes.

Without the leading `- ` the same lines merge or move the task. Either treat the lone bullet as the transfer or refuse it by name; a transfer bullet under a list header is already refused with `list_bullet_marker`. 12bc8bb5a made a `>` line always a transfer, and this is the form it does not cover.

---

\## Bug

- **Location:** `src/native/capture_language/draft.rs and editor_parse.rs (transfer claim)`

`bob capture --dry-run -- '- @dev+noodle > @lab#ideas'` plans a notebook note with the text `- @dev+noodle >`. `- @dev+noodle > @work` plans a new task with that text.

Unwanted text in the vault while the source task stays open.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-167: A `&gt;` transfer typed as a single list bullet is filed as text [open]"]
```
