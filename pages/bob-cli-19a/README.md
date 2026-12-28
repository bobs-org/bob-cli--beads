# Bead: bob-cli-19a — bob capture can file a new task inside a code fence

[Bead Pages](../README.md) / bob-cli-19a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-18w.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 00:39:43 EST

## Description

Proposed by `bob-cli-18w.1.3` (note #1), reproduced by the `bob-cli-18w.1` land agent.

In a note without a `## Tasks` heading, capture files a new task after the last line that
looks like a task. It does not skip code fences, so an example in a fence can win. The
new task then lands inside the fence and Bob never sees it as a task.

It also happens on `6dd8bd9e7`, before the epic changed capture.

---

\## Bug

- **Location:** `src/native/capture (where a task goes in a note without a Tasks heading)`

db.md holds '- [ ] #task Ship export ^export', a blank line, and a md fence around '- [ ] #task Only an example ^fenced'. Run 'bob capture -R "Ship import @db"'. The new task is written after the example, before the closing fence.

The task is saved but never appears as a task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19a: bob capture can file a new task inside a code fence [open]"]
```
