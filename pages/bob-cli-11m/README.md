# Bead: bob-cli-11m — sase-bob default install-venv pulls a PyPI sase/sase-core-rs that lacks the APIs main calls, so just check is red by default

[Bead Pages](../README.md) / bob-cli-11m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) · **Size:** medium
**Created:** 2026-12-20 15:18:27 EST

## Description

Proposed by bob-cli-11d.5 (note #1) and bob-cli-11d.7 (note #2), both PROPOSED FOLLOW-UP, and triaged by the bob-cli-11d land agent.

In sase-bob, the default `just install-venv` (no `SASE_PYTHON_PATH`/`SASE_RUST_CORE_PATH`) installs PyPI sase 0.18.1 and sase-core-rs 0.44.2. Current sase-bob main calls APIs those releases lack: `validate_task_dispatch`, `bead_create` `initial_attachments`, and the task-attachment import entrypoints (`prepare_task_attachment_import` & co.). In that venv `just check` fails six mypy checks in `sase_api.py` and the installed-sase contract tests. Phase agents kept misreading those failures as "environmental" and shipping red tests (the 11d.6/11d.8 notes). Only the source-backed venv (source sase + source sase-core binding + sase-research-artifacts) gives a meaningful gate. Fix the default dev path so `just check` either runs against compatible sase/sase-core or refuses loudly. For example: raise the minimum sase/sase-core-rs pins once those APIs are released, make `install-venv` detect and reject an incompatible installed sase, or document and enforce the source-backed setup.

---

\## Bug

- **Location:** `sase-bob Justfile install-venv and pyproject.toml sase/sase-core-rs dependency pins`

In sase-bob main 15ad1bf run just install-venv with no SASE_PYTHON_PATH, then sase tool run check: mypy reports missing attrs in src/bob_sase/sase_api.py and installed-sase contract tests fail; with SASE_PYTHON_PATH+SASE_RUST_CORE_PATH source checkouts those errors disappear

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11m: sase-bob default install-venv pulls a PyPI sase/sase-core-rs that lacks the APIs main calls, so just check is red by default [open]"]
```
