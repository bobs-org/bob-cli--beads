# Bead: bob-cli-1bo — ci\_build progress-row test fails whenever NO\_COLOR is set

[Bead Pages](../README.md) / bob-cli-1bo

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 10:30:52 EST

## Description

`scripts/lib/ci_build/tests/test_install.py`, `TerminalTests.test_progress_row_is_replaced_by_the_result`, expects a green check mark (`\033[32m`). The installer honours `NO_COLOR`, and the test does not clear it from the environment it passes on. So `just check-scripts` fails in any shell that sets `NO_COLOR=1`, as agent shells can.

Root cause: the test's environment. Remove `NO_COLOR` there. Check whether the other terminal tests in the file need the same.

Proposed by bob-cli-1az.1.7 (note 1) and reproduced by the bob-cli-1az.1 land agent.

---

\## CI failure

- **Node:** `ci_build.tests.test_install::TerminalTests.test_progress_row_is_replaced_by_the_result`

Deterministic: with NO_COLOR=1 it fails (1 of 39 tests), and with NO_COLOR unset all 39 pass, on the same tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1bo: ci_build progress-row test fails whenever NO_COLOR is set [open]"]
```
