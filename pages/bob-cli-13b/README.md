# Bead: bob-cli-13b — Stop Mac Capture agents from waiting hours on CI

[Bead Pages](../README.md) / bob-cli-13b

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-13a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-13a.plan.md) · **Assignee:** `bob-cli-13b.land`
**Created:** 2026-12-22 13:25:30 EST
**Plan:** [202612/mac\_ci\_wait\_loops.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md)

## Description

A Mac Capture change normally needs one precommit check and one landing check, each close to the real 35-minute run time plus the wait for one Mac, and no check is lost to a spent GitHub quota, a deadline that counts queueing, or a clean rebase. Every test and package check that runs today still runs.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-13b.1](bob-cli-13b.1.md) | Run Mac Capture CI on one Mac instead of three | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13b.2](bob-cli-13b.2.md) | Make macos-ci-check survive quota limits and long queues | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13b.3](bob-cli-13b.3.md) | Stop macos-ci-check from repeating finished work | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [bob-cli-13b.4](bob-cli-13b.4.md) | Try Intel Macs for precommit checks | ◐ in_progress | small | 2026-12-22 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13b: Stop Mac Capture agents from waiting hours on CI [in_progress]"]
    n1["bob-cli-13b.1: Run Mac Capture CI on one Mac instead of three [in_progress]"]
    n2["bob-cli-13b.2: Make macos-ci-check survive quota limits and long queues [in_progress]"]
    n3["bob-cli-13b.3: Stop macos-ci-check from repeating finished work [in_progress]"]
    n4["bob-cli-13b.4: Try Intel Macs for precommit checks [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n3
    n2 -.-> n4
```
