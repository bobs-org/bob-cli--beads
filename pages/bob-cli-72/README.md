# Bead: bob-cli-72 — Decide whether to retire project-date propagation onto residents (ADJ-8)

[Bead Pages](../README.md) / bob-cli-72

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6u.land` · **Size:** large
**Created:** 2026-10-12 18:02:48 EDT

## Description

\## Feature proposal

Decide, with Bryan, whether bob projects sync and nav should stop copying the ^prj inline date onto residents (raise-only copies, including the known limit that a hand edit moving the date earlier keeps old copies). If retired, #prj_is_blocked plus the project_schedule reason become the only signal. Needs a decision record and changes in sync, nav schedule and capture.

Out of scope for epic bob-cli-6u (plan:202610/prj_line_project_blocking.md lists it under Deliberately not doing / publish follow-ups); proposed by bob-cli-6u.17. The plan explicitly calls retiring ADJ-8 a separate decision.

## Notes

[2026-10-13T10:06:10Z · bob-cli-78.8] Cascade coordination: schedule_cascade = yes applies to Task Card Schedule changes on a ^prj, while project dates remain residence-only and are not copied to descendant notes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-72: Decide whether to retire project-date propagation onto residents (ADJ-8) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
