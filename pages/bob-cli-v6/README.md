# Bead: bob-cli-v6 — Group cascaded project cancels in period briefs and add a Stats dropped\_with\_project count

[Bead Pages](../README.md) / bob-cli-v6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ux.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md) · **Size:** large
**Created:** 2026-12-06 15:51:52 EST

## Description

\## Feature proposal

Group cascaded project cancels in period briefs and Stats. A `bob projects cancel` (or any ^prj cancel that cascades) closes every open resident with a `📁 project canceled` Cancel Log entry on one stamp; the sase_blog_drafts rehearsal cancelled 35 tasks at once. Today each of those rows counts individually in Stats `dropped` (docs/stats.md: "Non-recurring CANCELLED tasks cancelled on D") and in the period brief's dropped work, so one project gesture reads like 35 separate drops. Proposal: (1) in period briefs, list cascaded cancels as one grouped line per project ("⊘ P · took N open tasks with it") instead of N rows, recognizing them through the planner's pristine cascade-entry recognizer (`project_cancel::newest_pristine_cascade`); (2) add a Stats `dropped_with_project` count (and decide whether `dropped`/`net` should exclude it).


Proposed by bob-cli-ux.9 (PROPOSED FOLLOW-UP note #1) and listed under "Out of scope" in plan:202612/project_cancel_takes_its_work.md (Design §Out of scope); the epic only changed how cancels are written and restored, not how Stats or period briefs aggregate them. Triaged by the bob-cli-ux land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v6: Group cascaded project cancels in period briefs and add a Stats dropped_with_project count [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.land][1] | Check status and links after the timed-out link/update command | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md

<!-- sase:referenced-by:end -->
