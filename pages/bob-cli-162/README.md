# Bead: bob-cli-162 — bob records show takes a comment in nested code as the record's title

[Bead Pages](../README.md) / bob-cli-162

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 16:47:13 EST

## Description

Proposed by bob-cli-152.1.4 (note #4), reproduced and triaged by the bob-cli-152.1 land agent on bob-cli 6eaea565c (grammar 63), 2026-12-24. Older than that epic, which only made `>` accept more notes.

Root cause: `first_heading` in `src/native/records/show.rs` finds code blocks with `rules::track_fence`, which misses a fence indented more than three spaces, and it does not stop at the first bullet. `rules::live_lines`, added in 78cb17087, skips such blocks.

---

\## Bug

- **Location:** `src/native/records/show.rs first_heading`

Give an album record no title and no H1, and put a fenced block with `# not a title` four spaces deep under a bullet. `bob records show question code` prints `not a title` as the title, and also reports `title: record is missing a title`.

A wrong title in the record listing; nothing is written.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-162: bob records show takes a comment in nested code as the record's title [open]"]
```
