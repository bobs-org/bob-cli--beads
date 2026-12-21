# Bead: bob-cli-11x.1 — Fail closed on list-bullet directive errors

[Bead Pages](../README.md) / [bob-cli-11x](README.md) / bob-cli-11x.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7f.plan.md) · **Assignee:** `bob-cli-11x.1` · **Size:** small
**Created:** 2026-12-21 08:39:34 EST · **Closed:** 2026-12-21 09:07:52 EST
**Plan:** [202612/same\_capture\_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)

## Description

list-directives: fix bead bob-cli-11u. Unknown, unfinished, and repeated item directives on @route list bullets must refuse in capture-parse, dry-run, and real capture alike.

## Notes

[2026-12-21T14:07:52Z · bob-cli-11x.1] Fail-closed list-bullet directives: parse_capture_item_with_sase now returns item_scoped_error when resolve_item_scoped fails on a list item, instead of discarding it with .ok(). Verified: unknown (%xyz), unfinished (bare %), and repeated (%n %n) directives on @route list bullets refuse in capture-parse diagnostics, dry-run, and real capture with the same codes as blank-line items; escaped literals still parse; single %n keeps list_bullet_marker; bad later bullet refuses with no write. New regression test execution_list_bullet_directive_errors_match_blank_line in capture_language/tests/lists.rs. fmt clean, project clippy gate clean, 1067 lib + 2709 capture CLI tests green, docs-check passed. Bug bead bob-cli-11u left open for triage; its fix is in this diff.

## Dependencies

- **Blocks:** [bob-cli-11x.3](bob-cli-11x.3.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.1/README.md) | [bob-cli-11x.1](bob-cli-11x.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`caaddf0`](https://github.com/bobs-org/bob-cli/commit/caaddf0b722c85177737bb80ddf8e276cbbf5c29) | fix(capture): refuse unknown, unfinished, and repeated item directives on list bullets | [bob-cli-11x.1](bob-cli-11x.1.md) | 2026-12-21 09:09:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.1][1] | Need full page and notes | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.1/README.md

<!-- sase:referenced-by:end -->
