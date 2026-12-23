# Bead: bob-cli-14n — Keep a new sase recipe from taking the next code block's closing fence when backtick pairing is off

[Bead Pages](../README.md) / bob-cli-14n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 09:30:05 EST

## Description

Proposed by `bob-cli-133.1.4` (note #2). Plain Markdown does the same without Bob SASE, so the epic did not cause it.

---

\## Feature proposal

With backtick pairing off, typing a new three-backtick `sase` opener above another three-backtick block in the same task lets the new recipe take that block's lines and closing fence. Enter then stays native, because `saseStartRecipe` (`plugins/bob-sase/src/067-opener.js`) sees a fence that already has a closer. Compare the note index with and without the new opener line. If the closer belonged to another block before the opener was typed, add an empty payload line and a new closer as in the ordinary case.


The approved plan told Enter to respect any existing matching closer, so the phase did exactly that. Obsidian's default pairing avoids the case.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14n: Keep a new sase recipe from taking the next code block's closing fence when backtick pairing is off [open]"]
```
