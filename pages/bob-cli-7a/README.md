# Bead: bob-cli-7a — Project Task glossary term omits inherited sub-project blocking through parent:

[Bead Pages](../README.md) / bob-cli-7a

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-78.land` · **Size:** small
**Created:** 2026-10-13 06:38:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-78][1] | Follow-up proposed by every phase of this epic (memory_glossary=no) |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-78/README.md

<!-- sase:links:end -->

## Description

Proposed by every bob-cli-78 phase (bob-cli-78.1 through .8) as a PROPOSED FOLLOW-UP, because the epic's
auto-decision memory_glossary = no forbade the edit inside the epic.

The Project Task strand says "while either blocks it, every open task in the note is Blocked and tagged
#prj_is_blocked" and links only decisions/projects-block-from-prj-line. Since bob-cli-78 that is incomplete:
a project also inherits every ancestor project's ^prj reasons through frontmatter `parent:` (recursively);
an inheriting ^prj is itself [?] and tagged #prj_is_blocked, and so is every open task in its note.

---

\## Memory update

- **Path:** `glossary/project-task.md`

Add one sentence: while an ancestor project (through parent:, recursively) is blocked, its ^prj and every open task in its note are Blocked and tagged #prj_is_blocked too; link [[decisions/subprojects-inherit-project-blocking]].

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7a: Project Task glossary term omits inherited sub-project blocking through parent: [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
