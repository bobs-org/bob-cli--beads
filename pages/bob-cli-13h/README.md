# Bead: bob-cli-13h — macos-ci-check hides the runner's own error when a job dies before any test

[Bead Pages](../README.md) / bob-cli-13h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-125.1.land/README.md) · **Size:** small
**Created:** 2026-12-22 14:11:32 EST

## Description

Proposed by bob-cli-125.1.2 (note 7) and triaged by the bob-cli-125.1 land agent. The gap predates that epic.

When a job dies before any test or compiler error, `macos-ci-check` prints only "no test names could be extracted from the failed-job logs". The log had the answer: "The runner has received a shutdown signal" and exit code 143. The reader has to fetch the log to learn that the runner died and no test failed.

Root cause: `extract_diagnostics` looks only for compiler errors and watchdog lines.

Fix: when no test name and no diagnostic is found, print the runner's own error lines (`##[error]...` and the shutdown message). Add an offline case that uses the real `gh run view --log-failed` line format.

Change both copies together: `scripts/dev/macos-ci-check` in bob-cli and `Scripts/macos-ci-check` in bob-mac-capture, plus both test files. bob-cli-13b is rewriting this script now, so start after it lands.

---

\## Bug

- **Location:** `scripts/dev/macos-ci-check: extract_diagnostics and print_failure_names`

Judge bob-cli run 50971965518, whose Linux job ended with exit 143 while compiling. The gate prints 'no test names could be extracted from the failed-job logs' and nothing about the shutdown.

Agents spend extra steps, or misread an infrastructure failure as a code failure.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13h: macos-ci-check hides the runner's own error when a job dies before any test [open]"]
```
