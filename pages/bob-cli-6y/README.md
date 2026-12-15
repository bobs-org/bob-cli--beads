# Bead: bob-cli-6y — bob-ledger-tools 'blocked by project' pill for #prj\_is\_blocked residents

[Bead Pages](../README.md) / bob-cli-6y

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6u.land` · **Size:** medium
**Created:** 2026-10-12 18:02:26 EDT · **Closed:** 2026-11-17 11:08:21 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-77][1] | 6y adds a project pill in the same ledger-tools ledger decoration area |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-77/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Render a ledger chip/pill on rows tagged #prj_is_blocked (residents Blocked by their project's ^prj) that names the project and links its ^prj line, so a project-blocked row reads differently from a row blocked by its own prerequisites. The tag is machine-owned (reconcile is the authority); the pill is render-only.

Out of scope for epic bob-cli-6u (plan:202610/prj_line_project_blocking.md lists it under Deliberately not doing / publish follow-ups); proposed by bob-cli-6u.17.

## Notes

[2026-10-13T10:06:11Z · bob-cli-78.8] Cascade coordination: reconcile now tags inherited descendant ^prj lines and their open residents with #prj_is_blocked; the ledger pill should show the parent project as the blocking source.

[2026-11-17T16:08:21Z · 1dh] Superseded by epic bob-cli-ft (closed 2026-11-02): #prj_is_blocked rows render a distinct chevron ^ blocked-reason mark with tooltip "Blocked · via project <stem>" (bob-plugins 142c-block-marks-model.js:334) plus a Task Card line (321-task-card-block-marks.js:138). The clickable ^prj link was deliberately not built (the ft plan says marks never navigate); +1 this bead if that link is still wanted. Verified during 2026-11-17 bead triage.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6y: bob-ledger-tools 'blocked by project' pill for #prj_is_blocked residents [closed]"]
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
