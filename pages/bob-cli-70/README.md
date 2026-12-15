# Bead: bob-cli-70 — bob projects list shows each project's open-prerequisite count and inline ^prj start date

[Bead Pages](../README.md) / bob-cli-70

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6u.land` · **Size:** medium
**Created:** 2026-10-12 18:02:38 EDT

## Description

\## Feature proposal

Add a 'waits on N' (open ^prj Depends-On prerequisites) and a start-date (^prj inline [scheduled::]) column to bob projects list human and JSON output. This replaces the projects-by-date view that frontmatter scheduled used to give Properties/Bases.

Out of scope for epic bob-cli-6u (plan:202610/prj_line_project_blocking.md lists it under Deliberately not doing / publish follow-ups); proposed by bob-cli-6u.17.

## Notes

[2026-11-17T16:11:26Z · 1dh] 2026-11-17 triage (re-scope): 4570a7ea added prj.scheduled and blocked.waits_on to the JSON output; only the human-output columns remain.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-70: bob projects list shows each project's open-prerequisite count and inline ^prj start date [ready]"]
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
