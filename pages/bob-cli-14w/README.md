# Bead: bob-cli-14w — obsidian-mail-close-checkbox-e2e.cjs cannot run: lib.waitForDebugger is not a function

[Bead Pages](../README.md) / bob-cli-14w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 12:42:49 EST

## Description

Proposed by bob-cli-13r.1.10 (note 2), triaged by the bob-cli-13r.1 land agent. Line 365 calls lib.waitForDebugger, and no script in the repo defines it. It fails the same way on a9692fd8. While it was broken, mail checkbox clicks in Reading view skipped the Mail Close Card, which d3570220 fixed. Use the launcher the newer e2e scripts use (see obsidian-question-close-e2e.cjs), run it, and make the offline self-test fail when a library function is missing.

---

\## Bug

- **Location:** `bob-plugins scripts/obsidian-mail-close-checkbox-e2e.cjs:365`

node scripts/obsidian-mail-close-checkbox-e2e.cjs

Regressions in the mail close guard for checkbox clicks go unnoticed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14w: obsidian-mail-close-checkbox-e2e.cjs cannot run: lib.waitForDebugger is not a function [open]"]
```
