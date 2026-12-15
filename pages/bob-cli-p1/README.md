# Bead: bob-cli-p1 — test-command-mode-runner budgets case fails against the wall clock under suite load

[Bead Pages](../README.md) / bob-cli-p1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-o6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.land/README.md) · **Size:** small
**Created:** 2026-11-21 19:20:13 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-d9][1] | bob-cli-d9/dd.2 fixed the FIFO race in the same test file by gating on fake-bob events; the same remediation pattern applies here |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-d9/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-o6.5 (note #2, PROPOSED FOLLOW-UP) and triaged by the bob-cli-o6 land agent. The case times read and writer budgets against the wall clock, so heavy parallel suite load blows the deadline. Suggested remediation: gate the lifecycle on fake-bob events instead of elapsed time, as bob-cli-dd.2 did for the FIFO test in this same file.

---

\## Flake report

- **Test:** `scripts/test-command-mode-runner.cjs::read budgets kill; writer budgets mark overdue; stop stops`
- **Repro:** `npm test in bob-plugins on athena under load (load average ~60)`

Failed once in a full npm test on athena at load average ~60 during the bob-cli-o6.5 gates (2026-11-20; 4.8 s observed where the budget expects less). Passed 2/2 alone on that tree and 1/1 on a clean c5f5a1b worktree — load-only, serial passes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-p1: test-command-mode-runner budgets case fails against the wall clock under suite load [ready]"]
```
