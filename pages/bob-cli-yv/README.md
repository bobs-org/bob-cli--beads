# Bead: bob-cli-yv — Promote writes the created\_at birth minute when the bullet already carries a Tasks field

[Bead Pages](../README.md) / bob-cli-yv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** small
**Created:** 2026-12-15 09:07:11 EST

## Description

Proposed by bob-cli-y6.11.1.1 (PROPOSED FOLLOW-UP note #2), recorded as bob-cli-y6 DISCOVERED ISSUE #2, triaged by the bob-cli-y6 land agent.

---

\## Feature proposal

Promote (Ctrl+Shift+], task-status-cycler `src/030-task-toggles.js` `promoteCreatedBirth` / `getPromoteLineToObsidianTaskRewrite`) writes a `[created_at::]` birth minute even when the bullet already carries a Tasks field after its text, e.g. `- Pay rent [due:: 2026-12-20]`. Today the companion rides the single end-of-line `[created_at:: M] [created::D]` edit, which lands inside the Tasks suffix, so the taskInstants resolver refuses it and promote falls back to date-only (valid, never wrong, and documented in docs/task-instants.md Rollout). Fix sketch: when the single-edit check fails, place `created_at` through `api.taskInstants.place` on the date-only line and emit it as a second insertion edit at the Tasks-run start in original-line coordinates (with cursor mapping), plus a test.


Proposed by bob-cli-y6.11.1.1 (note #2) and recorded on bob-cli-y6 as DISCOVERED ISSUE #2. The epic's witness rule says a writer that cannot place a valid companion writes the date alone, so this subcase is a documented, correct fallback rather than an epic defect; extending promote's coverage is an enhancement.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yv: Promote writes the created_at birth minute when the bullet already carries a Tasks field [ready]"]
```
