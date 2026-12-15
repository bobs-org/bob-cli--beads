# Bead: bob-cli-x0.1 — bob ref rows emit parent\_chain (bob-cli)

[Bead Pages](../README.md) / [bob-cli-x0](README.md) / bob-cli-x0.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8y.plan` · **Assignee:** `bob-cli-x0.1` · **Size:** small
**Created:** 2026-12-11 08:07:56 EST · **Closed:** 2026-12-11 09:34:59 EST
**Plan:** [202612/refs\_cmd\_p\_scope\_filter.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_cmd_p_scope_filter.md)

## Description

chain: add the additive `parent_chain` field (HomeResolver ancestry, area and project notes only, nearest first, `closed` flags, `[]` when no home) to every `bob ref list` / `find` / `show` row under schema 1, with synthetic-vault tests, a before/after bench, and docs/ref.md; `-P` keeps its direct-parent semantics.

## Notes

[2026-12-11T14:33:10Z · bob-cli-x0.1] BENCH: `bob ref list -R all -A -f json` on the live vault (1511 rows, 74 distinct parents), release builds of 1fdef9b1 (before) vs this phase (after), 30 interleaved runs each under load avg ~10: wall min 0.785s before vs 0.779s after, child CPU min 0.885s vs 0.873s; medians swung either way with load. Noise-level, so the pass stays in build_index (inline per row, memoized per resolved parent and per project status). Output diff: all 1511 rows identical apart from parent_chain, which always sits between parent and task; sase hybrid membership = 259 (matches plan), sase_ref -> [sase, dev], obsidian_ref -> [].

[2026-12-11T14:33:17Z · bob-cli-x0.1] PROPOSED FOLLOW-UP: three book-birth tests fail identically on clean master df172ded — e567457e (bob-cli-wa, fix(books): chaptered-book repairs) switched born ^prj lines to `Read [[ref/books/<id>|<Title>]]!` without updating native::highlights_ref::tests::book_birth::missing_books_note_births_a_project_and_is_byte_stable (expects `#task #prj #ref [[ideas]]`), tests/cli highlights::book_state::progress_moves_state_and_the_current_chapter, and highlights::scan_integration::v2_two_births_share_one_parent_and_settle; `just check` is red until they are updated.

[2026-12-11T14:33:43Z · bob-cli-x0.1] VERIFIED: finished the partial df172ded. The walk now starts at the frontmatter parent (not the residence-projected row.parent), uses ProjectStatus::parse(...).is_terminal() for closed, has a typed lowercase kind enum, and memoizes chains per resolved parent and status per project. The ref note itself is never read. 12 synthetic-vault tests in ref_library/parent_chain_tests.rs cover: sub-project depth, a root:true mid-chain project, a type:ref collection walked through, a parent reaching no home, missing/dangling/ambiguous parents, an inbox area, closed done/canceled projects, a book project, an archived done/ task, [[bob.md|bob]] path links, cycles, JSON order (parent, then parent_chain, then task), and -P staying direct-parent. Fixed the docs/ref.md paragraph the earlier run spliced mid-sentence and added the -P line under bob ref list. cargo fmt, clippy, and just docs-check pass. just check: everything passes except 3 book-birth tests that fail identically on clean master (see the PROPOSED FOLLOW-UP). epic-symbols: none.

[2026-12-11T14:34:59Z · bob-cli-x0.1] Closed by explicit `sase stitch create -B close` after create_commit landed 7c59e5dd ("feat(ref): walk parent_chain from the frontmatter parent"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-x0.1` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-x0.3](bob-cli-x0.3.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.1/README.md) | [bob-cli-x0.1](bob-cli-x0.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`df172de`](https://github.com/bobs-org/bob-cli/commit/df172ded7bd9fc60deafd7e86c5f83e2e88f5a2f) | feat(ref): emit parent ancestry on library rows | [bob-cli-x0.1](bob-cli-x0.1.md) | 2026-12-11 08:27:48 EST |
| bob-cli | [`7c59e5d`](https://github.com/bobs-org/bob-cli/commit/7c59e5dde2fb4c371d3451db3c6410ead72b6803) | feat(ref): walk parent\_chain from the frontmatter parent | [bob-cli-x0.1](bob-cli-x0.1.md) | 2026-12-11 09:34:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x0.1][1] | Need the phase scope, notes, and design file before completing assigned work | 4 |
| read-by | [agent:bob-cli-x0.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x0.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x0.land/README.md

<!-- sase:referenced-by:end -->
