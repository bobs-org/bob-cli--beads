# Bead: bob-cli-wa.3 — Phase state: reading state, JSON, and \`bob ref today\`

[Bead Pages](../README.md) / [bob-cli-wa](README.md) / bob-cli-wa.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6c.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6c.plan.md) · **Assignee:** `bob-cli-wa.3` · **Size:** medium
**Created:** 2026-12-09 11:13:06 EST · **Closed:** 2026-12-09 20:35:47 EST
**Plan:** [202612/books\_as\_chaptered\_projects.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md)

## Description

state: chapter-derived book reading state, additive book JSON on list/show/find, and bob ref today targeting the current chapter as the one ! break.

## Notes

[2026-12-10T01:25:29Z · bob-cli-wa.3] PROPOSED FOLLOW-UP: lib test native::capture::tests::template::planning_each_template_matches_planning_its_expansion fails identically on the clean base tree (bare-URL template homes); unrelated to book state work

[2026-12-10T01:35:47Z · bob-cli-wa.3] state phase done and verified: BookFacts helper (chain order, current/blocker, derive) + chapter-derived reading state in status.rs (source book_chapters:R/T) + additive book JSON on list/show/find (rows stripped on list/find, kept on show) + today retargets current chapter (task.block_id ch-NN, empty-book prj fallback, book_blocked refusal) + sync drives frontmatter status from chapters without touching prj/chapters. Audit: Mac Capture decodes task loosely (no protocol change), no plugin consumer. Verified: fmt clean, just lint gate passes, lib/books+ref_library+reading_plan unit green, new book_state e2e 5/5, full cli 4869 pass, workspace 50 binaries ok; sole failure is pre-existing capture-template test reproduced on clean tree (PROPOSED FOLLOW-UP noted). epic-symbols clean.

## Dependencies

- **Depends on:** [bob-cli-wa.2](bob-cli-wa.2.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.7](bob-cli-wa.7.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.8](bob-cli-wa.8.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.3/README.md) | [bob-cli-wa.3](bob-cli-wa.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`fc1d5a4`](https://github.com/bobs-org/bob-cli/commit/fc1d5a4c4afa2e399ba9af04907111fa3ce3b545) | feat(ref)!: chapter-derived reading state, book JSON, and today chapter targeting | [bob-cli-wa.3](bob-cli-wa.3.md) | 2026-12-09 21:03:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-wa.8][2] | Need shipped behavior and close notes of sibling phases to document books contract accurately | 1 |
| read-by | [agent:bob-cli-wa.9][3] | Need shipped behavior and close notes of sibling phases to verify live in the vault | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.9/README.md

<!-- sase:referenced-by:end -->
