# Bead: bob-cli-15o.1.1 — The root field kind

[Bead Pages](../README.md) / [bob-cli-15o.1](bob-cli-15o.1.md) / bob-cli-15o.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.1` · **Size:** medium
**Created:** 2026-12-24 08:42:52 EST · **Closed:** 2026-12-24 10:06:51 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

## Description

root-kind: bob-cli. Add `values: root`, let a root album use either `area` or `root`, validate and complete its values, and lock the field.

## Notes

[2026-12-24T15:06:35Z · bob-cli-15o.1.1] For root-views and later: src/native/records/root.rs holds the root rule. root_order(AreaContext) is the one shared root order (open and closed; menus filter on `open`), and AreaLookup::validate_record_value checks area and root links. Until root-views lands, a root-field album with walk_by omitted walks flat (walk_by_origin "none"), walk_by.set refuses `root`, slices[] is empty, and needs_area counts every record.

[2026-12-24T15:06:42Z · bob-cli-15o.1.1] PROPOSED FOLLOW-UP: capture stores an area that a choice rule names even when that note is gone — `bob records new` refuses the album (album_rule_area_missing), but `bob capture` reads one album by itself and writes the bad link. Reproduced in a scratch vault; it predates this phase. Root fields are already covered by refuse_unusable_rule_roots in src/native/records/plan.rs, which could cover area too.

[2026-12-24T15:06:51Z · bob-cli-15o.1.1] Added values: root. Verified: sase tool run check passed (fmt, clippy, all tests; run d3edfa52bfa040447c7fa7ac657d53f7) and bob-docs check passed. A scratch root album with root and no area passes bob albums check; every row of the field table has a test; valid roots are tested for an area, a top project, a root: true project, a closed project, and a project with no area above it.

## Dependencies

- **Blocks:** [bob-cli-15o.1.2](bob-cli-15o.1.2.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.1/README.md) | [bob-cli-15o.1.1](bob-cli-15o.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b36229f`](https://github.com/bobs-org/bob-cli/commit/b36229fa84cfc25607d206bc4c95316ec3cc1619) | feat(records): let a root album file its records by root | [bob-cli-15o.1.1](bob-cli-15o.1.1.md) | 2026-12-24 10:07:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15o.1.1][1] | Check for changes before closing | 2 |
| read-by | [agent:bob-cli-15o.1.2][2] | See what phase 1 landed | 2 |
| read-by | [agent:bob-cli-15o.1.5][3] | Need what earlier phases landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.5/README.md

<!-- sase:referenced-by:end -->
