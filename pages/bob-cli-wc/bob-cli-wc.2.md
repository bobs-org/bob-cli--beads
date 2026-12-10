# Bead: bob-cli-wc.2 — Record Link index model (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-wc](README.md) / bob-cli-wc.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6d.plan.md) · **Assignee:** `bob-cli-wc.2` · **Size:** medium
**Created:** 2026-12-09 12:07:36 EST · **Closed:** 2026-12-09 13:11:10 EST
**Plan:** [202612/record\_ref\_plus\_and\_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)

## Description

record-link-index: build the synchronous, read-only, same-album Record Link index in bob-ledger-tools with content-aware invalidation and a cold/warm state, plus the Record links rule in bob-cli docs/records.md.

## Notes

[2026-12-09T18:11:10Z · bob-cli-wc.2--3] Verified bob-ledger-tools build, focused Record Link tests (15/15), full bob-plugins npm test (exit 0; 48/48 perf checks), bob plugins sync, and no remaining epic symbols. docs:check and bob-cli just docs-check passed earlier with unchanged inputs.

## Dependencies

- **Blocks:** [bob-cli-wc.3](bob-cli-wc.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.2.md) | [bob-cli-wc.2](bob-cli-wc.2.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c2b6b5e`](https://github.com/bobs-org/bob-cli/commit/c2b6b5eb0f8e615d47cf1dfb189793ad881fab0a) | docs(records): document Record Link behavior | [bob-cli-wc.2](bob-cli-wc.2.md) | 2026-12-09 12:54:55 EST |
| bob-plugins | [`bob-plugins@dfd242e`](https://github.com/bobs-org/bob-plugins/commit/dfd242ebc8cd99e747b457a0442723c9e1e3e4b6) | feat(ledger-tools): add same-album Record Link index | [bob-cli-wc.2](bob-cli-wc.2.md) | 2026-12-09 12:55:24 EST |
| bob-plugins | [`bob-plugins@54bf26b`](https://github.com/bobs-org/bob-plugins/commit/54bf26bf1f48dabb6647aa6536cdff803275cdda) | fix(ledger): preserve grouped rows and snippet underscores | [bob-cli-wc.2](bob-cli-wc.2.md) | 2026-12-09 13:06:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.2--1][1] | Need the phase scope, notes, design source, and required decisions before continuing verification | 2 |
| read-by | [agent:bob-cli-wc.2--2][1] | Verify the completed Record Link implementation and close its assigned phase after checks | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Reread descendant notes for full nested closeout review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
