# Bead: bob-cli-ps — Record decisions:requirements-wear-the-criterion-diamond after the auto-declined epic decision

[Bead Pages](../README.md) / bob-cli-ps

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-pq.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pq.land/README.md) · **Size:** small
**Created:** 2026-11-23 14:58:23 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-pq][1] | Epic whose phases proposed this record; plan auto-declined memory_req_mark_record |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-pq/README.md

<!-- sase:links:end -->

## Description

Proposed by every phase of epic bob-cli-pq (Task requirements wear the criterion diamond): bob-cli-pq.1 note #2, pq.2 note #1, pq.3 note #2, pq.4 note #1, pq.5 note #5, and pq.7 note #1. Triaged by the bob-cli-pq land agent.

The epic plan (plan:202611/task_reqs_criterion_diamond.md) offered `memory_req_mark_record` with default `no`. It was auto-decided `no` and no human reviewed it. The epic shipped the criterion diamond across bob-cli, bob-plugins, and Bob Mac Capture, and `glossary:task-requirement` now describes the rendering. Why the diamond was chosen, and what was rejected, is recorded only in the plan and the research report (research:202611/task_reqs_display_redesign).

Ask Bryan whether to add the record. If he approves, write it in the web's standard shape:

- **Applies to:** bob-cli, bob-plugins, and Bob Mac Capture.
- **Claim:** one constant mark; state by fill; indentation is the only depth cue; the Mac draft never hides bytes; marks come from bob state, never from `[ ]` bytes.
- **Why:** the plan's Context and Design calls.
- **Rejected:** depth-counted runs, a constant `⌗⌗`, a `req` text label, rings, ghost checkboxes, `↳`, pills, rails, and progress fractions.
- **Cost:** a second look change days after the first; one more shape to learn; CLI met lines use `✓`, not `◆`.
- **Reopens when:** Bryan finds the diamond too quiet after the 0.92em → 1em knob, or wants per-requirement ticks (a model change, not a style change).
- **Evidence:** the research ref, the plan, and the phase commits (bob-cli cb7b9ab1, 87ee683a, f6cf62cf, bd67dfc8; bob-plugins ddbf8bd9, c8846754, b2c37102; bob-mac-capture c6c9c13e, ff157b0e).

Link it to [[decisions:task-reqs-are-met-with-their-task]]. That record does not describe rendering, so do not mark it superseded. If Bryan declines, close this bead as canceled.

---

\## Memory update

- **Path:** `decisions/requirements-wear-the-criterion-diamond.md`

Add a new decision record (Applies to, Claim, Why, Rejected, Cost, Reopens when, Evidence) for the criterion diamond requirement mark, linked to decisions:task-reqs-are-met-with-their-task; requires Bryan's approval because the epic auto-declined it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ps: Record decisions:requirements-wear-the-criterion-diamond after the auto-declined epic decision [ready]"]
```
