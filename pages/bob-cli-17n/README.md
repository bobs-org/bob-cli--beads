# Bead: bob-cli-17n — Read the log of ignored bead changes in mid January 2027 and decide on enforcement

[Bead Pages](../README.md) / bob-cli-17n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 04:49:02 EST

## Description

Named as separate work by the plan of bob-cli-16u.1 and filed by its land agent, for `bob-cli-16u`.

Since 2026-12-26 an edit to a running Bob task puts one note on its bead, and SASE reminds the agent of it. Bryan chose not to fail a run that ignores the reminder even after its extra turn (`fail_ignored = no`), so `bead.changes.enforcement` stays off and SASE only logs such runs.

Look at that log around the middle of January 2027, once some weeks of edits are in it: how many changes were sent, how many were read, and which runs finished without reading one. Then recommend to leave it, to reword the reminder, or to set `bead.changes.enforcement: enforce` in chezmoi's SASE configuration on both servers. `decisions:task-text-stays-live-on-its-bead` names this log as a reason to reopen it.

---

\## Feature proposal

Review how many Bob task changes agents read or ignored, and recommend whether to turn on bead.changes.enforcement.

It needs a few weeks of real edits, which did not exist when bob-cli-16u.1 landed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17n: Read the log of ignored bead changes in mid January 2027 and decide on enforcement [open]"]
```
