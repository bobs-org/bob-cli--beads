# Bead: bob-cli-s9.10.1.5 — Cache Gmail list inputs while reading live receipt journals

[Bead Pages](../README.md) / [bob-cli-s9.10.1](bob-cli-s9.10.1.md) / bob-cli-s9.10.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.md) · **Assignee:** `bob-cli-s9.10.1.5` · **Size:** medium
**Created:** 2026-11-30 18:29:59 EST · **Closed:** 2026-11-30 22:37:06 EST
**Plan:** [202611/remaining\_note\_caches.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md)

## Description

gmail-facts: cache saved-mail frontmatter and note-local backlink/watching facts while preserving hidden-folder membership, byte/error handling, and current account-scoped archive receipts and dead-link journals.

## Notes

[2026-12-01T03:37:06Z · bob-cli-s9.10.1.5] Implemented gmail-list-facts cache (namespace gmail-list-facts schema 1, folder-fingerprinted, template post-load) with specialized hidden-aware inventory preserving exact .md/.MD, symlink, archive, zorg, byte/error semantics; live dead-link and archive journals re-read every report. Added tests/gmail_list_cache.rs (10 tests: poison warm-hit, cross-binary, backlink-only, journal-only footer, folder/account, hidden/.MD/invalid/symlink/duplicates, template rerender, folder-file fatal, corruption/unwritable, create/delete/rename) plus existing list unit tests. Verified: lib gmail 671 passed, gmail_shell 71 passed, gmail_sync 49 passed, snapshot_cache 9 passed, tasks_cache 3 passed; fmt/clippy clean; epic-symbols empty. Benchmark athena BOB_DIR=~/bob gmail list -a -f json: warm median 184.3ms p95 187.2ms, cold median 179.8ms (near-floor, cache hits proven by poison), warm/bypass identical, cache 2.5K.

## Dependencies

- **Depends on:** [bob-cli-s9.10.1.2](bob-cli-s9.10.1.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.5/README.md) | [bob-cli-s9.10.1.5](bob-cli-s9.10.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`fe35c8d`](https://github.com/bobs-org/bob-cli/commit/fe35c8d7ce525e383728e9cbab76e5ba810b9d79) | feat(gmail): cache gmail list inputs with live receipt journals | [bob-cli-s9.10.1.5](bob-cli-s9.10.1.5.md) | 2026-11-30 22:38:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.10.1.5][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.5/README.md

<!-- sase:referenced-by:end -->
