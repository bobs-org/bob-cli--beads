# Bead: bob-cli-10e — Reviewed one-time unpack of the long recurring task titles into title, reqs, and named drawers

[Bead Pages](../README.md) / bob-cli-10e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-105.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.land/README.md) · **Size:** medium
**Created:** 2026-12-16 23:43:17 EST

## Description

Proposed by bob-cli-105.13 (note #5) and triaged by the bob-cli-105 land agent.

---

\## Feature proposal

The bob-cli-105 recurring-task epic (plan `202612/recurring_task_continuity.md`, follow-up 6) shipped "the recipe travels, the record stays": a recurring task's reqs, named drawers (every bold drawer except Notes), and open subtasks now move to the next occurrence on every managed close. Before it, nothing under a recurring task survived completion, so Bryan packed procedures, `copy[…]` templates, and `run:` chips into titles of up to 470 characters. The plan counted 14 of the 24 open recurring rows over 160 characters.

Proposal: an agent-assisted, reviewed, one-time unpack of those long recurring titles into a short title plus reqs (standing steps) and named drawers (such as `**Template**` for copy chips and standing text), following `docs/recurring-tasks.md` (routing table and pilot checklist) and `decisions:task-block-anatomy`. The agent drafts each rewrite and Bryan approves it per task, through a gate or a reviewable diff. Nothing is automatic, and vault writes happen only after approval. Use `bob freshness list` to confirm no `recurring_*` lints afterwards.


The epic's plan explicitly lists this as a follow-up ("A reviewed one-time unpack of the 14 long recurring titles... Agent-assisted, never automatic") and lists "Automatic vault-wide title rewriting" as out of scope. Phases may not write to the live vault, and each rewrite needs Bryan's judgment, so it could not ride the epic. bob-cli-105.13 (note #5) proposed it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10e: Reviewed one-time unpack of the long recurring task titles into title, reqs, and named drawers [open]"]
```
