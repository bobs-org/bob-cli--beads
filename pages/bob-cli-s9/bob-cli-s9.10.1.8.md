# Bead: bob-cli-s9.10.1.8 — Reuse parsed reconcile inputs without weakening its captured read set

[Bead Pages](../README.md) / [bob-cli-s9.10.1](bob-cli-s9.10.1.md) / bob-cli-s9.10.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.md) · **Assignee:** `bob-cli-s9.10.1.8` · **Size:** medium
**Created:** 2026-11-30 18:30:00 EST · **Closed:** 2026-11-30 23:54:51 EST
**Plan:** [202611/remaining\_note\_caches.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md)

## Description

reconcile-facts: cache expensive file-local parsing against exact captured input digests, preserve all source reads and preflight validation, and measure task reconcile with unchanged lock and retry behavior.

## Notes

[2026-12-01T04:54:30Z · bob-cli-s9.10.1.8] PROPOSED FOLLOW-UP: completion::vault::completion_is_read_only fails on clean base too (snapshot-facts.json written during bob __complete); reproduces identically at HEAD 4454c239 without reconcile-facts changes

[2026-12-01T04:54:38Z · bob-cli-s9.10.1.8] PROPOSED FOLLOW-UP: workspace clippy gate fails on clean base for test gmail_list_cache (dead-code: Harness::run and poison_fact never used in that binary); reproduces identically at HEAD 4454c239

[2026-12-01T04:54:51Z · bob-cli-s9.10.1.8] reconcile-facts done: per-note task lines + pomodoro themes + root-area hues cached in new reconcile-facts namespace, keyed by exact captured bytes digest + path + raw settings bytes + build identity via a new vault_cache captured-bytes entrypoint that never re-reads disk (same envelope, lock-admission, BOB_NO_CACHE rules). Capture loop, UTF-8/error behavior, membership, archive on-demand parses, lock/retry/preimage paths unchanged; 9/9 new tests/reconcile_cache pass (poison-proven hits, settings/vault invalidation, unrelated-edit reuse, concurrency, invalid-UTF8 parity, clock-advance stability), lib vault_cache 10/10, lib task_status 250, cli task_status_hooks 201, other cache suites green, docs-check passes. athena release on real vault (5906 scanned): cold 4816ms / warm 4585ms / bypass 4649ms medians, warm byte-identical to bypass; file-local grammar is ~1-5% of runtime, remainder is mandatory capture + assembly (quantified limitation). Pre-existing failures recorded as PROPOSED FOLLOW-UPs (completion_is_read_only, gmail_list_cache clippy), both reproduce on clean HEAD.

## Dependencies

- **Depends on:** [bob-cli-s9.10.1.3](bob-cli-s9.10.1.3.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.8/README.md) | [bob-cli-s9.10.1.8](bob-cli-s9.10.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9f1db05`](https://github.com/bobs-org/bob-cli/commit/9f1db05de02addfeec02f0893490752238d9e14b) | feat(reconcile): add reconcile-facts vault-cache namespace | [bob-cli-s9.10.1.8](bob-cli-s9.10.1.8.md) | 2026-11-30 23:56:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.10.1.8][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.8/README.md

<!-- sase:referenced-by:end -->
