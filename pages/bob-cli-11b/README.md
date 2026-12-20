# Bead: bob-cli-11b — SASE Symvision rejects eight unused public symbols from the ACE updates stopwatch

[Bead Pages](../README.md) / bob-cli-11b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-117.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.land/README.md) · **Size:** small
**Created:** 2026-12-20 10:34:07 EST

## Description

In sase at e786a8d86d, open sase-bob via /sase_repo and pass its printed path in SYMVISION_EXTERNAL_REPO_PATHS to just _lint-symvision. After URI resolution, eight public definitions from 60403aa4b1 lack cross-file production use under src/sase/ace. They are _update_attempts_model.update_stage_for, _update_runs_model.{update_stage_for,RunEstimate,nearest_rank}, update_runs.{update_runs_path,load_update_run_history} and tui/update_stopwatch.{StopwatchView,format_running_duration}. The two stage helpers duplicate the same mapping. Read SASE ace, tui and symvision memory. Consolidate or privatize local helpers and remove dead exports per policy, adjust tests and confirm Symvision plus guarded check. No link to task-image behavior.

---

\## CI failure

- **Node:** `sase::check::lint(symvision)::ACE update stopwatch unused-public`

Two Symvision passes over clean SASE source with the actual sase-bob checkout resolved report the identical eight symbols. The definitions and production uses are local to those modules.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11b: SASE Symvision rejects eight unused public symbols from the ACE updates stopwatch [open]"]
```
