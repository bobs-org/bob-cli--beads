# Bead: bob-cli-17m — Shorten SASE's own agent launch, about 95 seconds from admission to a running agent

[Bead Pages](../README.md) / bob-cli-17m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** large
**Created:** 2026-12-26 04:48:46 EST

## Description

Named as separate work by the plan of bob-cli-16u.1 and filed by its land agent. The task behind it is `bob-cli-16u`, which asks for agents to start as soon as possible after `#agent` is added.

That epic cuts the time from tag to admission to a target of 90 seconds. What is left is SASE's own launch: about 95 seconds from an admitted launch to a running agent, measured in `research:202612/bob_task_live_updates/bob_task_live_updates__final.md`. With the epic's changes it is the largest single step, and it slows every SASE agent, not only Bob's.

Measure where the time goes (checkout lease and preparation, prompt and memory rendering, provider start), then shorten the largest parts.

---

\## Feature proposal

Measure the launch step by step and shorten its largest parts.

bob-cli-16u.1 covers the time from the tag to admission. The launch itself is SASE's and serves every agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17m: Shorten SASE's own agent launch, about 95 seconds from admission to a running agent [open]"]
```
