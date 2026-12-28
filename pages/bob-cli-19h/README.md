# Bead: bob-cli-19h — Keep one private SASE run out of a public agents sidecar

[Bead Pages](../README.md) / bob-cli-19h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-18s.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.land/README.md) · **Size:** large
**Created:** 2026-12-28 10:06:00 EST

## Description

SASE has no way to keep one run, or the output of one monitor, out of a public agents sidecar. Any commit in an agent hood publishes every run in it. Found by bob-cli-18s.1.1 (note 4), which had to check a private gtd task from an agent of the public bob-cli project and could only avoid a leak by never printing the text.

Proposed: a per-run private switch in the sase repository. A run marked private keeps its transcript and its monitor output out of the public sidecar, whichever project it belongs to.

---

\## Feature proposal

A per-run private switch in sase that keeps the transcript and monitor output of a run out of the public sidecar.

It is a change to the sase repository, and bob-cli-18s.1 only touches Bob's repositories.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19h: Keep one private SASE run out of a public agents sidecar [open]"]
```
