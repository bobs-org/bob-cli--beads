# Bead: bob-cli-uj.2 — Outline-safe \`bob albums update\`: preserve, refuse, and reparent

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.2` · **Size:** medium
**Created:** 2026-12-05 07:53:57 EST · **Closed:** 2026-12-05 10:27:59 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

outline_updates: make every `bob albums update` choice op and the span writer carry mapping-form choices intact (today `choice.add` and `choice.move` silently drop them). Refuse removing a choice that has children, and refuse turning an outlined field into a list. Add `parent` to `choice.add` and `choice.set`, with cycle and descendant exclusion and compaction back to the string form. Return a dry-run `tracks` consequence that names the moved and rewritten pages.

## Notes

[2026-12-05T15:27:40Z · bob-cli-uj.2] PROPOSED FOLLOW-UP: just check lib+cli failures are pandoc 3.1.3 rejecting commonmark_x+alerts (`The extension alerts is not supported for commonmark_x`) in highlights_ref/meet_route/note_snapshot/ref_library — none of those files were touched; albums update tests 53/53 passed, fmt and clippy green

[2026-12-05T15:27:59Z · bob-cli-uj.2] Outline-safe albums update: mapping-form choices survive add/move/set; parent on choice.add/set with compaction, cycle/self/unknown/list/depth refusals, choice_has_children, choice_parent_list_field; tracks preview names field/choices/moves/rewrites; mixed block+flow bytes and undo round-trips covered; docs/records.md and update/mod.rs wire examples updated. just check: fmt+clippy green, albums update 53/53, remaining 24 failures are host pandoc 3.1.3 alerts (noted as PROPOSED FOLLOW-UP).

## Dependencies

- **Depends on:** [bob-cli-uj.1](bob-cli-uj.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.11](bob-cli-uj.11.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.12](bob-cli-uj.12.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.2/README.md) | [bob-cli-uj.2](bob-cli-uj.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d1741d2`](https://github.com/bobs-org/bob-cli/commit/d1741d25c8abe5b36f2e648f90ea8e53ef993fcd) | feat(albums): keep mapping-form choices through albums update | [bob-cli-uj.2](bob-cli-uj.2.md) | 2026-12-05 10:29:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.2][1] | Need the phase scope, design file, notes, and DECISIONS before implementing | 3 |
| read-by | [agent:bob-cli-uj.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md

<!-- sase:referenced-by:end -->
