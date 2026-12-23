# Bead: bob-cli-13b.3 — Stop macos-ci-check from repeating finished work

[Bead Pages](../README.md) / [bob-cli-13b](README.md) / bob-cli-13b.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-13a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-13a.plan.md) · **Assignee:** `bob-cli-13b.3` · **Size:** medium
**Created:** 2026-12-22 13:25:31 EST
**Plan:** [202612/mac\_ci\_wait\_loops.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md)

## Description

gate-reuse: rerun only the jobs that missed a Mac, join a run already testing the same files, and accept a green check after a clean rebase.

## Dependencies

- **Depends on:** [bob-cli-13b.1](bob-cli-13b.1.md) ◐ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13b.2](bob-cli-13b.2.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13b.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13b.3/README.md) | [bob-cli-13b.3](bob-cli-13b.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-125.1.land][1] | Map leftover issues onto this phase | 1 |
| read-by | [agent:bob-cli-12d.1.land][2] | Check whether it covers landed reruns after master moves | 1 |
| read-by | [agent:bob-cli-13b.2--1][3] | Check whether the next phase has started and already covers the whole-run rerun seen in the live check | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-125.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.2.md

<!-- sase:referenced-by:end -->
