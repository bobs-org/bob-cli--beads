# Bead: bob-cli-11a — Isolate three sase-bob research tests from the installed research\_swarm macro

[Bead Pages](../README.md) / bob-cli-11a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-117.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.land/README.md) · **Size:** small
**Created:** 2026-12-20 10:33:57 EST

## Description

In sase-bob 96e585e with SASE e786a8d86d and current Rust bindings, run pytest on tests/test_harvest.py::test_research_harvest_grant_proof_and_declined_via_tick tests/test_preview_area_check.py::test_preview_shows_all_modes_without_task_text_or_project_keys tests/test_scan.py::test_qualify_exposure_and_recheck_destination_respect_mode_visibility. The harvest row is absent at test_harvest.py:2147, preview reports a disallowed mode at test_preview_area_check.py:110, and test_scan.py:1006 gets research_swarm_unavailable. The tests assume a live #research_swarm, supplied by sase_research_artifacts outside the plugin's CI dependencies. detect_research_swarm_macro() is false in isolation. Stubbing only bob_sase.enforcement._has_research_swarm_macro to true makes all three pass there. Give these positive scenarios deterministic capabilities, retain negative coverage and production refusal, and rerun the three tests and guarded check without relying on user plugins. Pre-existing baseline witness 0f66a272e2b4383843fdf047fb10a0ce from the proposing phase.

---

\## CI failure

- **Node:** `tests/test_scan.py::test_qualify_exposure_and_recheck_destination_respect_mode_visibility`

All three fail consistently in isolation on clean HEAD and pass together with the macro installed or with only the macro availability probe stubbed. The phase also saw them on the unchanged base.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11a: Isolate three sase-bob research tests from the installed research_swarm macro [open]"]
```
