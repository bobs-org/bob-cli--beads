# Bead: bob-cli-11x.5 — Draft-aware capture-complete

[Bead Pages](../README.md) / [bob-cli-11x](README.md) / bob-cli-11x.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7f.plan.md) · **Assignee:** `bob-cli-11x.5` · **Size:** medium
**Created:** 2026-12-21 08:39:35 EST · **Closed:** 2026-12-21 16:11:34 EST
**Plan:** [202612/same\_capture\_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)

## Description

draft-complete: add --draft-candidates. In this capture rows come first, with &- / &^id inserts and reparse-verified two-edit splices. Rows that would add a duplicate or a cycle show as disabled. &^ narrows the picker to draft rows only. Single-edit rows serve older clients and shell completion.

## Notes

[2026-12-21T21:11:14Z · bob-cli-11x.5] PROPOSED FOLLOW-UP: docs-check budget — trim the unchanged docs/develop/plugins/plugin-apis.md (10,737/8,000 words) and docs/reference/plugins/bob-navigation-hotkeys.md (6,026/6,000 words); docs-check reports these budgets as errors.

[2026-12-21T21:11:34Z · bob-cli-11x.5] Implemented draft-aware completion and docs; cargo fmt, just check, docs reference generation, focused tests, and amp/star/tilde lane benchmark passed. docs-check remains blocked by two untouched documentation word-budget errors, recorded as a proposed follow-up.

## Dependencies

- **Depends on:** [bob-cli-11x.3](bob-cli-11x.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11x.7](bob-cli-11x.7.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11x.8](bob-cli-11x.8.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.5/README.md) | [bob-cli-11x.5](bob-cli-11x.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f20b648`](https://github.com/bobs-org/bob-cli/commit/f20b648b08309465a0b4ccd6cdb90205c91dd3ef) | feat(capture): add draft-aware completion candidates | [bob-cli-11x.5](bob-cli-11x.5.md) | 2026-12-21 16:13:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.5][1] | Need the phase scope, design file, notes, and governing decisions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.5/README.md

<!-- sase:referenced-by:end -->
