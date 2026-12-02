# Bead: bob-cli-sr.7 — Clips throughout notebooks

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.7` · **Size:** medium
**Created:** 2026-12-01 12:12:52 EST · **Closed:** 2026-12-02 04:21:04 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

clip-notebooks: line-owned clips and slots in notebook notes, sub-notes, notebook lists and `#Section` bullets, plus notebook-creation seeding (`@parent^id@ Summary %n %c` and seed bullets). Keeps `notebook_holds_no_tasks`.

## Notes

[2026-12-02T09:20:51Z · bob-cli-sr.7] PROPOSED FOLLOW-UP: just docs-check fails on docs/reference/glossary.md generated drift (run just docs-gen); reproduces with our docs stashed

[2026-12-02T09:21:04Z · bob-cli-sr.7] Line-owned %c on notebook notes, sub-notes, lists, #Section bullets, and notebook-create seeding. Parent-line slots refuse children via has_nested_children=!sub_bullets.is_empty(); list flattening keeps nested indent. Four-surfaces corpus in clip_surfaces/notebooks.rs; parse-span kinds match clips[]. notebook_holds_no_tasks still holds. just check green (fmt, clippy warn-only, workspace tests). Pre-existing just docs-check glossary drift recorded as PROPOSED FOLLOW-UP. epic-symbols clean.

## Dependencies

- **Blocks:** [bob-cli-sr.12](bob-cli-sr.12.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.5](bob-cli-sr.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.7/README.md) | [bob-cli-sr.7](bob-cli-sr.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6683569`](https://github.com/bobs-org/bob-cli/commit/6683569938701fab3f2c6bba76a1562dc05ef9dd) | feat(capture): land line-owned %c clips throughout notebooks | [bob-cli-sr.7](bob-cli-sr.7.md) | 2026-12-02 05:11:58 EST |
| bob-cli | [`78fea3f`](https://github.com/bobs-org/bob-cli/commit/78fea3fa9ac2613977bce9b70892b2dd1881068b) | fix(capture): register clip digest flag and keep record %c | [bob-cli-sr.7](bob-cli-sr.7.md) | 2026-12-02 05:14:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.7][1] | Need the phase scope, notes, and design before close | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.7/README.md

<!-- sase:referenced-by:end -->
