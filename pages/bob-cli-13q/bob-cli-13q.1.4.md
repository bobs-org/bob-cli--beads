# Bead: bob-cli-13q.1.4 — Commit guarded file and journal changes together

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.4` · **Size:** medium
**Created:** 2026-12-22 18:33:40 EST · **Closed:** 2026-12-23 00:06:23 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

transaction: Factor a lock-held, crash-recoverable write from vault_rewrite for answers and queue application, including binary files and ignored journals.

## Notes

[2026-12-23T05:05:43Z · bob-cli-13q.1.4] PROPOSED FOLLOW-UP: A crash in the middle of a relation or theme rename leaves its journal event behind — `vault_rewrite::run` appends the rename event to `.bob/relations/<host>.jsonl` or `.bob/themes/<host>.jsonl` in its opaque `post_write` hook, which the crash intent does not cover. A crash between that append and the commit rolls the notes back but keeps the event, and the next sync commits it. An in-process failure restores only `.bob/relations`, so a theme rename that fails verification keeps its event too. This predates the phase and was left alone to preserve existing callers. Fix: have both renames pass the append as a planned file with exact bytes, as `FileChange::append` does for `commit_locked`.

[2026-12-23T05:05:50Z · bob-cli-13q.1.4] FOR resolve AND queue: call `vault_rewrite::commit_locked(vault, child_env, message, Vec<FileChange>)` with `bob_sync.lock` held. Call `recover_pending` BEFORE reading the files, because `commit_locked` refuses with `recovery_pending` while an intent exists. `FileChange` takes exact bytes, `None` for absent. Journals go through `FileChange::append`, which sets `force_add` and closes a torn last line. Codes: stale_note, unsafe_path, git_busy (unfinished merge or rebase), recovery_pending, not_a_worktree, agent_request_refused, io, verify_failed. It does not carry review digests. A file someone saves mid-write keeps that save, is named in the message, and nothing is committed. Drop the `allow(dead_code)` on `mod locked` and the `allow(unused_imports)` below it once something calls it.

[2026-12-23T05:06:23Z · bob-cli-13q.1.4] Verified: cargo fmt --check, the just lint clippy gate and the full workspace tests (10,969 lib and bin, 6,500 integration, 0 failed). commit_locked lands binary rewrites, creates, deletes and an ignored journal in one commit and leaves unrelated dirty and staged work alone. Tests crash it at every boundary: before each write, with new bytes staged beside a file, after the last write, after git add, after the commit, and after the commit is recorded. Before the commit, recovery restores bytes, modes and index; after it, recovery keeps the commit. Also covered: stale files, a save mid-write, a failing commit hook, a commit that lands but reports an error, escapes and planted symlinks, CRLF normalization, and recovery of version 1 intents. vault_rewrite::run now uses the same core with its codes and messages kept. No memory notes or docs changed.

## Dependencies

- **Depends on:** [bob-cli-13q.1.2](bob-cli-13q.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13q.1.5](bob-cli-13q.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.4/README.md) | [bob-cli-13q.1.4](bob-cli-13q.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`76f2f91`](https://github.com/bobs-org/bob-cli/commit/76f2f91947234c2534068f4010c5e2f41bb05dc1) | feat(vault): commit files and journals together under a held lock | [bob-cli-13q.1.4](bob-cli-13q.1.4.md) | 2026-12-23 00:07:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.12][1] | Need the notes earlier phases left for the drill | 1 |
| read-by | [agent:bob-cli-13q.1.4][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-13q.1.5][3] | Sibling phase notes for the resolve contract | 1 |
| read-by | [agent:bob-cli-13q.1.6][4] | Sibling phase notes for contracts the card draws from | 1 |
| read-by | [agent:bob-cli-13q.1.9][5] | Sibling phase notes for queue phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.9/README.md

<!-- sase:referenced-by:end -->
