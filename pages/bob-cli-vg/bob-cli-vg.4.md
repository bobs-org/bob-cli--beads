# Bead: bob-cli-vg.4 — Archive transplant for done/ reading tasks

[Bead Pages](../README.md) / [bob-cli-vg](README.md) / bob-cli-vg.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8b.plan` · **Assignee:** `bob-cli-vg.4` · **Size:** large
**Created:** 2026-12-06 21:46:06 EST · **Closed:** 2026-12-07 03:02:53 EST
**Plan:** [202612/ref\_reparent\_residence\_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)

## Description

archive-transplant: let `bob ref reparent` move a closed reading task archived under done/ into the destination's done archive under its close month, healing links and the projected parent, gated by the archive_transplant decision.

## Notes

[2026-12-07T08:02:53Z · bob-cli-vg.4] Archive-to-archive transplant for bob ref reparent is implemented and verified: closed reading-task subtrees move into the destination parent's done/ archive under the close-month heading, two-route parent/embed projection is repaired, missing dest archives are created through guarded writes, second run is a no-op, and move-back argv restores residence. Planner unit tests, CLI reparent/reparent_archive tests, just docs-gen, just docs-check, and just check all passed. Close only this phase bead.

## Dependencies

- **Depends on:** [bob-cli-vg.2](bob-cli-vg.2.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.4.md) | [bob-cli-vg.4](bob-cli-vg.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4816230`](https://github.com/bobs-org/bob-cli/commit/4816230f2f06bbf469b5289e97860d5ea19dc855) | feat(ref)!: transplant closed archived reading tasks on reparent | [bob-cli-vg.4](bob-cli-vg.4.md) | 2026-12-07 03:06:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.land/README.md

<!-- sase:referenced-by:end -->
