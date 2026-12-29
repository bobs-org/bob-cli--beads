# Bead: bob-cli-1an — sase artifact link add takes over 3 minutes in bob-cli, so agents think it hung

[Bead Pages](../README.md) / bob-cli-1an

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1a5--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1a5.md) · **Size:** large
**Created:** 2026-12-29 16:50:08 EST

## Description

`sase artifact link add` takes minutes in this project, so agents take it for a hang and give up. The link is then lost, or typed into a bead note instead: `bob-cli-16x` and `bob-cli-qy` both say the command "hung", and so did three of my own tries, cut off at 100 to 120 s.

It is not hung. One run left alone finished correctly in 196 s (apollo, load average about 14). At 45 s the process had used 41 s of CPU time, on one core. Interrupting it at 75 s landed in the event store, under `snapshot` -> `_durable_candidates` -> `candidate_from_event` in `src/sase/sdd/_artifact_link_event_store.py`, which was building one candidate per stored event.

The project's store holds 2,708 files (12 MB) under `link-events/` in the plans sidecar. That is too little data to need minutes to read once, so the snapshot may be rebuilt several times in one command. I did not confirm that. For comparison, `sase artifact link list` on one bead took 11 s.

**Done when** adding one link takes a few seconds with a store this size.

---

\## Bug

- **Location:** `sase: src/sase/sdd/_artifact_link_event_store.py snapshot / _durable_candidates`

From a bob-cli workspace, run: time sase artifact link add bead:<a> related bead:<b> "<why>". It took 196 s on apollo on 2026-12-29.

Agents following /sase_new_task time out on the link step, and related beads stay unlinked.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1an: sase artifact link add takes over 3 minutes in bob-cli, so agents think it hung [open]"]
```
