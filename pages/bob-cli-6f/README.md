# Bead: bob-cli-6f — Make the reading task the sole status authority so task-driven ref status never waits for --write-pdfs

[Bead Pages](../README.md) / bob-cli-6f

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5y.land.md) · **Size:** large
**Created:** 2026-10-09 22:40:28 EDT

## Description

\## Feature proposal

Make the located `#task #ref` reading task the sole authority for a reference's reading status, so task-driven changes (Bryan checks `[x]`, Alt+N to Next, `[/]`) reach the ref note's frontmatter `status` and the PDF marker without waiting for an explicit `bob ref scan --write-pdfs`. Today (bob-cli-5y kept R5 unchanged) `bob ref list` derives status live from the task and reports `status_sync: pending`, but the frontmatter and `refs.base` views lag until a `--write-pdfs` scan, and a non-`-w` scan refuses with "reference note changed but --write-pdf was not supplied" when a marker write is needed. Proposed in plan:202610/ref_tasks_live_with_parent.md closeout step 5 ("making the task the sole status authority so task-driven changes never wait for --write-pdfs").


The bob-cli-5y plan explicitly kept the marker/frontmatter/checkbox status policy (R5, "Out of scope: Making the task the sole status authority") so the epic changed only where the checkbox lives. Changing which side wins touches the PDF-marker write policy, conflict handling, and the `[?]` overlay, and deserves its own design.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6f: Make the reading task the sole status authority so task-driven ref status never waits for --write-pdfs [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cdx][2] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
