# Bead: bob-cli-s3.5 — Documentation sweep and memory

[Bead Pages](../README.md) / [bob-cli-s3](README.md) / bob-cli-s3.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.6t.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.6t.linker.w0.md) · **Assignee:** `bob-cli-s3.5` · **Size:** medium
**Created:** 2026-11-29 14:26:42 EST · **Closed:** 2026-11-29 23:51:55 EST
**Plan:** [202611/capture\_percent\_task\_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md)

## Description

docs: rewrite every bob-cli doc page that teaches `s:`, `z:`, or `$` for the `%` family, fix the freshness who-stamps contract, add search-smoke coverage, and apply the accepted memory decisions.

## Notes

[2026-11-30T04:51:42Z · bob-cli-s3.5] PROPOSED FOLLOW-UP: migrate copy miss — move_task_blocked_birth error message still formats s:N (src/native/capture/project_note.rs) instead of %sN; docs quote it verbatim

[2026-11-30T04:51:55Z · bob-cli-s3.5] Docs sweep done: capture-syntax token index and %f/%s/%z/%p sections with retired s:/z:/$//p: rows, capture.md grammar glance/scheduling/snooze/directives/fresh/retired/grammar-35-36/JSON/snooze-completion, snooze.md + guide to %z/%s, projects/vault-format/configuration/task-deps/getting-started/task-merge to %p/%s, freshness §§1/5 + upkeep_birth_stamps=count, compatibility grammar 36, search-smoke %f/%f0/%s/%s<N>/%z<when>/%p/%p<N>, memory glossary x3 + 2 decision records with capture-sigils superseded-in-part. Verified: just fmt ok, just lint ok, just docs-check all gates passed (incl. 449 doc unit tests), just docs-gen clean, 8356 Rust tests ok with zero failures before 9-min ceiling (no Rust changes).

## Dependencies

- **Depends on:** [bob-cli-s3.4](bob-cli-s3.4.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s3.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.5/README.md) | [bob-cli-s3.5](bob-cli-s3.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`946d245`](https://github.com/bobs-org/bob-cli/commit/946d245c3f6a219621f9772899a6d69fa3fa0e4e) | docs(s3.5): sweep docs and memory to the % capture-directive family | [bob-cli-s3.5](bob-cli-s3.5.md) | 2026-11-29 23:53:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s3.5][1] | Need full bead with notes | 6 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s3.5/README.md

<!-- sase:referenced-by:end -->
