# Bead: bob-cli-1c3 — Alt+P can freeze Obsidian for 6 to 17 s on a large note: the mention mirror re-reads the note for every line

[Bead Pages](../README.md) / bob-cli-1c3

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.land/README.md) · **Size:** small
**Created:** 2027-01-02 01:44:08 EST

## Description

Proposed by bob-cli-1bq.1.1 (note 2) and seen again by bob-cli-1bq.1.14 (note 3). The land agent of bob-cli-1bq.1 confirmed the loop in the source at bob-plugins 41aa2a8c.

About 1 Alt+P roll in 10 froze Obsidian for 6 to 17 s on whole sase.md and bob.md (athena, Obsidian 1.16.2), on base dca065f1 too. A CPU profile of one 20 s freeze on sase.md put 17 s in mirrorMentionHandEdit -> relationMentionSourceOwnerLine -> findTaskLineByTrailingBlockId.

**Root cause.** findTaskLineByTrailingBlockId calls isObsidianTaskAtLine(content, index) for every line before it looks at the block ID, and each call splits and indexes the whole note again. The cost grows with the square of the note.

**Fix.** Test getTrailingBlockId(line) === wanted first, or pass lines and line contexts that were computed once. Check the six callers in 594a-relation-hand-edit.js. The freeze on bob.md was not profiled.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/080-dependency-identity.js:39 (findTaskLineByTrailingBlockId)`

In bob-plugins run npm run profile:obsidian -- --big-note sase.md, or press Alt+P about 20 times on a task in a note of 1,200 lines.

Obsidian stops for many seconds while Bryan rolls a priority. Idea notes make the notes smaller but do not remove the cause.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c3: Alt+P can freeze Obsidian for 6 to 17 s on a large note: the mention mirror re-reads the note for every line [open]"]
```
