# Bead: bob-cli-11i — SASE TUI import closure exceeds its startup budget on master (test\_tui\_app\_import\_stays\_under\_startup\_budget)

[Bead Pages](../README.md) / bob-cli-11i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) · **Size:** large
**Created:** 2026-12-20 15:17:19 EST

## Description

Proposed by bob-cli-11d.3 (note #2, PROPOSED FOLLOW-UP) and triaged by the bob-cli-11d land agent.

In the sase repo, `test_tui_app_import_stays_under_startup_budget` fails on clean master 31a0164cc4 and on the bob-cli-11d.3 phase tree alike: 11,907,433 normalized bytes against the 11,896,376 budget. `tools/tui_import_closure --diff` confirmed that 11d.3 added 0 bytes and 0 modules (the new task-attachment importer is not on the TUI startup path), so this predates the epic. Find which earlier change grew the TUI import closure. Then either trim that import back off the startup path, or deliberately rebudget with a justification. Never just raise the ceiling to get a green run.

---

\## CI failure

- **Node:** `tests/test_tui_startup_budget.py::test_tui_app_import_stays_under_startup_budget (sase repo)`

Deterministic byte budget: 11,907,433 vs 11,896,376 normalized bytes on clean sase master 31a0164cc4 and again on the phase tree

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11i: SASE TUI import closure exceeds its startup budget on master (test_tui_app_import_stays_under_startup_budget) [open]"]
```
