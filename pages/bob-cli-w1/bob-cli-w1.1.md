# Bead: bob-cli-w1.1 — Shared hidden-note predicate and subtree pass

[Bead Pages](../README.md) / [bob-cli-w1](README.md) / bob-cli-w1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8n.plan` · **Assignee:** `bob-cli-w1.1` · **Size:** medium
**Created:** 2026-12-08 14:29:05 EST · **Closed:** 2026-12-08 15:56:41 EST
**Plan:** [202612/hide\_tag\_note\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md)

## Description

hide-core: add one crate-wide #hide note predicate and a line-based pass that drops tagged subtrees, counts roots, never touches tasks, and removes emptied Notes sections, pinned by a shared vector fixture and property tests.

## Notes

[2026-12-08T20:56:41Z · bob-cli-w1.1--3] hide-core verified: shared #hide predicate and subtree pass with vector fixture and property tests. cargo fmt --check passes. Full just check clippy phase Finished with no errors (5m40s); test-phase rustc got SIGTERM signal 15 with no code diagnostics (environmental, both lib and lib-test). Targeted rerun green: cargo test -p bob-obsidian --lib native::markdown::hidden_notes, 5 passed; incremental clippy on lib+tests for collapsible_if/question_mark exits 0. epic-symbols reports no entries; no Justfile changes to re-key. Glossary note-bullet edit preserved; tree left uncommitted for host.

## Dependencies

- **Blocks:** [bob-cli-w1.4](bob-cli-w1.4.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [bob-cli-w1.6](bob-cli-w1.6.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w1.1.md) | [bob-cli-w1.1](bob-cli-w1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`10005b1`](https://github.com/bobs-org/bob-cli/commit/10005b1f8c9404acb937743f5a89e7981fd0e465) | feat(hide): add shared #hide note predicate and subtree pass | [bob-cli-w1.1](bob-cli-w1.1.md) | 2026-12-08 16:29:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w1.1--3][1] | Inspect phase scope to close after verification | 1 |
| read-by | [agent:bob-cli-w1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-w1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.land/README.md

<!-- sase:referenced-by:end -->
