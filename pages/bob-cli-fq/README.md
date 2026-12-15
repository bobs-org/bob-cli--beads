# Bead: bob-cli-fq — Add the \[buffer::\] occupied-span sentence to glossary:event-task

[Bead Pages](../README.md) / bob-cli-fq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fk.land` · **Size:** xsmall
**Created:** 2026-11-02 00:40:35 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-fk][1] | Proposed by every bob-cli-fk phase; skipped under memory_event_task_glossary=no |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fk/README.md

<!-- sase:links:end -->

## Description

Proposed by every bob-cli-fk phase (bob-cli-fk.1 #1, .2 #1, .4 #1, .5 #1, .6 #1) as a PROPOSED FOLLOW-UP. The epic's auto decision `memory_event_task_glossary = no` (default false; no human reviewed the plan) forbade editing glossary:event-task inside the epic, so the strand still says nothing about buffers.

Epic bob-cli-fk (plan:202611/gcal_event_buffers.md) added the Google-owned `[buffer:: -30m +15m]` field to Event Tasks. decisions:event-buffers-widen-the-span records the two-spans rule; docs/gcal.md "Buffers", docs/capture.md, and docs/reference/vault-format.md document it.

---

\## Memory update

- **Path:** `glossary/event-task.md`

Add one sentence: an Event Task may carry [buffer:: -30m +15m] (from -N/+M directive lines in the Google description, or hand-written), which widens the span the event occupies (MEET event runs, run-into-event warnings, agenda gaps, gcal sync phases and MEET spans), while the bold meeting span and timed close keep the bare meeting time. Link [[decisions:event-buffers-widen-the-span]]. Republish with sase memory init.

## Notes

[2026-11-17T16:11:08Z · 1dh] 2026-11-17 triage (re-scope): only the glossary half remains; decisions:event-buffers-widen-the-span already records the occupied-span rule.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fq: Add the [buffer::] occupied-span sentence to glossary:event-task [ready]"]
```
