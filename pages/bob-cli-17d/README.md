# Bead: bob-cli-17d — A task captured into ## Tasks swallows the text right below the heading

[Bead Pages](../README.md) / bob-cli-17d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 19:28:17 EST

## Description

Found by the bob-cli-16l.1 land agent on bob-cli 96d30e761 while checking the same defect for note bullets, which that epic's closing tale fixes in `plan_bullet_insertion` and `bullet_slot_below_heading`. Task capture is older and separate.

Root cause: `insert_task_block` in `src/native/capture/sections.rs` writes the task block with no blank line after it, and takes the first unindented line after a task as the end of that task, although Markdown reads a line that directly follows as its continuation. Reuse the rule that the tale adds for bullets.

---

\## Bug

- **Location:** `src/native/capture/sections.rs (insert_task_block)`

In a note with `## Tasks` and `Prose.` on the next line, run `bob capture '@t1 New task'`. Bob writes the task directly above `Prose.`. With `- [ ] #task One` and `Lazy.` on the next line, the new task goes between them.

Text is absorbed into a task in Obsidian. Only notes without a blank line there.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17d: A task captured into ## Tasks swallows the text right below the heading [open]"]
```
