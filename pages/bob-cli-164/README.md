# Bead: bob-cli-164 — Section menu after \`\>\` is empty while a quoted name with a space is still open

[Bead Pages](../README.md) / bob-cli-164

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 16:47:45 EST

## Description

Proposed by bob-cli-152.1.5 (note #3), reproduced and triaged by the bob-cli-152.1 land agent on bob-cli 6eaea565c (grammar 63), 2026-12-24. Older than that epic, which only made `>` accept more notes.

It happens for areas and records alike, and only once the open quote holds a space. A one-word open quote works, and so does the same text in plain capture. The cause is not pinned down; the `>` line is probably split at the space before the quote closes.

---

\## Bug

- **Location:** `src/native/capture_language/completion.rs (transfer completion fields)`

With `## Open threads` in work.md, run `bob capture-complete` at the end of `@dev+second > @work#"Open th`: no rows. `look @work#"Open th` lists the section, and so does the `>` line once the quote is closed.

No section rows in the capture panel until the closing quote is typed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-164: Section menu after `&gt;` is empty while a quoted name with a space is still open [open]"]
```
