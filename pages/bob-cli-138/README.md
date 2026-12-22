# Bead: bob-cli-138 — Per-note default machine for #agent tasks

[Bead Pages](../README.md) / bob-cli-138

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-122.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.land/README.md) · **Size:** large
**Created:** 2026-12-22 11:46:26 EST

## Description

Proposed by `bob-cli-122.11` (note 2); the bob-cli-122 plan deferred it until addressing
single tasks has had some use.

Today a task names its machine on its own fence (`sase @apollo`), and every other task
belongs to `agents.writer`. A note could name a default for its tasks instead, for example
a project whose work should always run on apollo.

Questions to settle first: whether Bryan addresses whole projects to one machine in
practice, whether a parent project's default is inherited, and how capture's MACHINE menu
shows a note default without reading the vault while typing. Read
`decisions:machine-owns-agent-request` first, because owner resolution would gain a third
source beside the block and the writer.

---

\## Feature proposal

Let a note name the default machine for its #agent tasks, for example a project whose work always runs on apollo.

Explicitly out of scope in the bob-cli-122 plan until addressing single tasks has had some use.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-138: Per-note default machine for #agent tasks [open]"]
```
