# Bead: bob-cli-15r — Leave the 💡 Keep link out of the title an agent's bead gets

[Bead Pages](../README.md) / bob-cli-15r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15g.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 07:54:45 EST

## Description

Proposed by `bob-cli-15g.1.5` (note #1). The `bob-cli-15g.1` land agent confirmed it in
source and on real beads.

`snapshot_title` in `src/native/agents/requests.rs` takes agent links, paren fields and
tags out of a task's title, but not the 💡 source link of a task that came from Google
Keep. The link then ends up in the title of the agent's bead, as in `bob-cli-133` and
`bob-cli-15g`, and takes most of a compact list row. Until now few agent tasks came from
Keep. Once `gkeep.sync` is on, every task it hands over has this link.

The title is part of the request that dispatch compares later. Check in sase-bob what
happens to requests that are already open, so that a shorter title is not taken for a
changed task. The link should stay reachable from the bead, for example in its body.

---

\## Feature proposal

bob agents requests should report a title without the 💡 source link, and the agent's bead should keep the link somewhere else.

bob-cli-15g.1 only files tasks. Every task with a 💡 link already read this way, and the fix changes the request contract that sase-bob compares.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15r: Leave the 💡 Keep link out of the title an agent's bead gets [open]"]
```
