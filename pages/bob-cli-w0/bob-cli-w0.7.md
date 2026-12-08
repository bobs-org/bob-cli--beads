# Bead: bob-cli-w0.7 — bob audible search for canonical book links

[Bead Pages](../README.md) / [bob-cli-w0](README.md) / bob-cli-w0.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8k.plan.md) · **Assignee:** `bob-cli-w0.7` · **Size:** medium
**Created:** 2026-12-08 11:49:59 EST · **Closed:** 2026-12-08 16:44:05 EST
**Plan:** [202612/audible\_books\_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)

## Description

audible_search: add a read-only `bob audible search WORDS` command over the public catalog. It prints ranked books with a ready-to-run create line, or the stem when the book is already filed, and has --json, --limit, and --marketplace.

## Notes

[2026-12-08T21:44:05Z · bob-cli-w0.7] Verified bob audible search: fake-curl CLI tests (ranked rows, filed stem, JSON, empty [] exit 1, marketplace, missing ref dir), unit parse/URL tests, refusal hints, completion kinds for WORDS, catalog/help goldens, just docs-gen and just docs-check (json-outputs under 6000). cargo fmt, clippy workspace gates, cargo test --workspace (all bins) plus cargo test --lib (9228 passed) after adding the WORDS kinds decision. No leftover --epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-w0.3](bob-cli-w0.3.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w0.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.7/README.md) | [bob-cli-w0.7](bob-cli-w0.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8101ac9`](https://github.com/bobs-org/bob-cli/commit/8101ac93dbbf8af12df2f1e4110acbd6770a4247) | feat(highlights): add bob audible search for catalog book links | [bob-cli-w0.7](bob-cli-w0.7.md) | 2026-12-08 17:07:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w0.7][1] | Need the phase scope, design file, notes, and DECISIONS before planning | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.7/README.md

<!-- sase:referenced-by:end -->
