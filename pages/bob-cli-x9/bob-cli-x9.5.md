# Bead: bob-cli-x9.5 — Pickers open on child lines under task-list items

[Bead Pages](../README.md) / [bob-cli-x9](README.md) / bob-cli-x9.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.5` · **Size:** medium
**Created:** 2026-12-12 10:11:58 EST · **Closed:** 2026-12-12 15:04:54 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

## Description

list-child-pickers: give admitted task-list child lines the same completion and needs as other child lines (bob-cli-pe).

## Notes

[2026-12-12T20:04:42Z · bob-cli-x9.5] PROPOSED FOLLOW-UP: capture-parse ignores a relationship marker at the start of a list bullet — for "@work" / "- &wo task one" it reports no need or span and keeps "&wo" in the body, and "- &work:wo task one" lists no dependency, while bob capture strips the marker, refuses the open one, and writes the finished one. parse_editor_list_item parses the bullet line with leading=false (src/native/capture_language/editor_parse.rs); execution extracts its modifiers with leading=true (item.rs). Same on base a3a3be09; the bullet line itself, not a child line.

[2026-12-12T20:04:54Z · bob-cli-x9.5] Task-list child lines now complete and report needs like ordinary child lines; bob-cli-pe is closed. Cause 1: both orphan checks used raw levels, so every list child looked parentless; they now share req_bullets::is_orphaned_line, which uses the effective level. Cause 2 (the open question): parse_editor_list_item kept modifier spans but dropped the modifiers, so list items had no needs, dependencies, dependency_target, or malformed-marker diagnostics; it now keeps them for the bullet line too. Section lists (@route#section) report dependency_unsupported_target, matching bob capture. '+' and '@' open their pickers but have no finished form in a list: both keep list_bullet_marker, and an open '+' also reports task_parent. Typing aliases follow the pickers; a spaced '.' on a task-list line now gives '&', not an '@' every list refuses. Tests: tests/list_children.rs (11 unit, 9 of the original 10 seen failing first) and tests/cli/capture/list_children.rs (4). Bytes: 21 drafts written with the a3a3be09 and new release binaries gave identical vault files. bench_capture on athena, 11 runs, p50/p95 before to after: parse-plain 6.8/7.4 to 7.2/8.1 ms, parse-typed 9.2/10.0 to 9.6/10.4, parse-link 6.9/7.4 to 7.4/8.2, complete-amp 139/172 to 131/143, complete-star 101/107 to 99/107, complete-tilde 142/152 to 139/151, complete-at 219/228 to 216/225, complete-plus 160/181 to 162/171; worst of 18 lanes +11% p95. A list child '&' goes from 7 ms (returned nothing) to 135 ms, the same as an ordinary child (136 ms). just check and just docs-check pass. No Mac change was needed. One PROPOSED FOLLOW-UP is recorded.

## Dependencies

- **Depends on:** [bob-cli-x9.4](bob-cli-x9.4.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [bob-cli-x9.6](bob-cli-x9.6.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.5/README.md) | [bob-cli-x9.5](bob-cli-x9.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`46e6f9b`](https://github.com/bobs-org/bob-cli/commit/46e6f9bfb300fc7c08281a51eee4b026d92c82f5) | fix(capture): open pickers on child lines under task-list items | [bob-cli-x9.5](bob-cli-x9.5.md) | 2026-12-12 15:06:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.5][1] | Confirm the phase bead closed | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.5/README.md

<!-- sase:referenced-by:end -->
