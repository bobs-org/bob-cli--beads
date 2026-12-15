# Bead: bob-cli-vs — Teach the bob\_ref skill bob ref reparent and specific birth parents

[Bead Pages](../README.md) / bob-cli-vs

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-vg.land` · **Size:** medium
**Created:** 2026-12-07 21:00:59 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-vg.2][1] | Proposing phase: PROPOSED FOLLOW-UP note #1 asked for this skill update after the reparent command contract landed |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vg/bob-cli-vg.2.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Teach agents the shipped reference reparent verb and specific birth parents.

1. Update the chezmoi skill source `home/sase/skills/bob_ref.md` (rendered to every
   provider's `skills/bob_ref/SKILL.md`). It stays read-only: agents propose commands
   for Bryan and never run them. Add (a) `bob ref reparent <REF> <PARENT>` (preview with
   `-d`, batch `-P <PARENT> <REF>...`) as the command to propose when a reference lives
   under the wrong parent, and (b) a specific `-P <parent>` (the most specific open
   sub-project, not a broad area) on every proposed `bob ref create <URL>` line. Today
   the skill mentions neither reparent nor `-P`.
2. Check where SASE research agent-report references (`ref/chat/`) choose their birth
   parent and whether it can name the specific sub-project. Research demand data: 77 of
   94 vault `parent:` changes since 2026-06-01 were agent reports under `ref/chat/`, and
   43 narrowed within one name family (for example `sase` to `sase_blog`).

Evidence: PROPOSED FOLLOW-UP note #1 on bob-cli-vg.2; plan
plan:202612/ref_reparent_residence_rule.md ("Out of scope here" in phase
reparent-command and "Follow-ups (not in this epic)"); research report
research:202612/ref_reparent_shared_residence_rule/ref_reparent_shared_residence_rule__final.md
section 1 "Demand shape". `bob ref reparent` shipped in bob-cli v0.8.0.


Epic bob-cli-vg built `bob ref reparent` and the reference-side gestures. Its plan
explicitly put this agent-instruction change out of scope: the skill lives in the chezmoi
repo, outside `sase/memory/`, and the epic's memory decisions authorized only the
glossary and decisions edits.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vs: Teach the bob_ref skill bob ref reparent and specific birth parents [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.land][1] | Confirm the task stream is valid after dropping the conflicting local update | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.land/README.md

<!-- sase:referenced-by:end -->
