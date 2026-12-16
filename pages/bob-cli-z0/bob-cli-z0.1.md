# Bead: bob-cli-z0.1 — Vault Git writes never escape to an enclosing repository

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.1` · **Size:** medium
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-15 11:09:58 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

git_root_guard: implement and close bead bob-cli-yx. Require the canonical vault root to equal the Git top level before any vault commit, sync, or inline-intake Git operation, and treat a nested non-root vault as local-only.

## Notes

[2026-12-15T16:09:41Z · bob-cli-z0.1] PROPOSED FOLLOW-UP: Name nested vaults in the generic "not a git worktree" skips — task_command_shell, randomize (git.mode not_a_worktree), gmail link, host_catalog and vault_rewrite now treat a vault nested in another checkout as non-Git via ob::detect_git_worktree, but their warnings still say "vault is not a git worktree"; switching them to ob::vault_git_root would print ob::NOT_OWN_REPOSITORY instead.

[2026-12-15T16:09:58Z · bob-cli-z0.1] git_root_guard done; closed bob-cli-yx. Added ob::vault_git_root (canonical vault == canonical --show-toplevel, dev/ino fallback) and routed ob::detect_git_worktree, ob::verify_bob_worktree, ob::commit_paths, collect_done git, highlights_ref guard git_status + doctor, inline intake and prose VaultGit through it. Nested vault => local-only: prose snapshot sync not_git + 'vault is not its own Git repository; kept locally, nothing committed'; vault-sync refuses; intake leaves the PDF queued (not_a_worktree); commit_paths refuses before git add. Tests: tests/cli/vault_git_root.rs (nested -m -w then -s v1 -w with inline intake: parent refs/index bytes/log and bare remote unchanged; vault-sync refusal; true-root commit+file+push; symlinked root and linked worktree commit) — both nested tests fail on the unfixed tree; unit tests in ob.rs and highlights_ref/guard.rs. Docs: docs/vault-git-sync.md#vault-git-root, prose.md sync field, highlights-ref-sync.md queue reason. Gates: just check exit 0 (53 test binaries ok), just docs-gen + docs-check pass. Budget: detection cost unchanged (rev-parse --show-toplevel on ~/bob 1.41 ms median / 2.07 ms p95 vs --is-inside-work-tree 1.46 / 2.03); commit_paths adds one such spawn (~1.4 ms) per commit. Live ~/bob is its own top level, so it is unaffected.

## Dependencies

- **Blocks:** [bob-cli-z0.11](bob-cli-z0.11.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.3](bob-cli-z0.3.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.8](bob-cli-z0.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.1/README.md) | [bob-cli-z0.1](bob-cli-z0.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`72ba354`](https://github.com/bobs-org/bob-cli/commit/72ba35417effcde9eac8816cd1f4ef6a4f2ae9c9) | fix(vault-git): never commit, sync, or intake into a repository that encloses the vault | [bob-cli-z0.1](bob-cli-z0.1.md) | 2026-12-15 11:11:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.16][2] | Extract exact timing figures for each phase from the untruncated notes | 2 |
| read-by | [agent:bob-cli-z0.2][3] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.3][4] | Precedent: how z0.1 closed and handled bob-cli-yx | 1 |
| read-by | [agent:bob-cli-z0.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.3/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->
