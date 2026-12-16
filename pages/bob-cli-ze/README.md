# Bead: bob-cli-ze — Tag existing tasks from capture with @route:id %o:\<tag\>

[Bead Pages](../README.md) / bob-cli-ze

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md) · **Size:** large
**Created:** 2026-12-15 23:30:11 EST

## Description

\## Feature proposal

Let capture add a catalog tag to an existing task: `@route:id %o:agent` writes `#agent` onto that task's line. Grammar 50 refuses every `%o:<tag>` on existing-task items with the shape copy from task_tag_policy (src/native/task_tag_policy.rs); see docs/capture.md 'Tags'. This needs its own decision record, because it reopens decisions:capture-reserves-clock-tags and decisions:capture-percent-o-writes-off on the existing-task clause. It also needs the guarded task-edit path, so the agent_request_refused guard, freshness, and tag_conflict against the task's current tags hold. Bob Mac Capture's TAGS menu would then enable rows on existing-task lines. Plan follow-up 1 of plan:202612/percent_o_tag_family.md; proposed on bob-cli-yz.2 (note #1).

Settled out of scope in the epic plan (R6, 'v1 is new-task-only'): including it would reopen two accepted decisions and change the epic's phase graph.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ze: Tag existing tasks from capture with @route:id %o:&lt;tag&gt; [open]"]
```
