# Bead: bob-cli-yx — Prevent Bob vault Git writes and pushes from escaping to an enclosing repository

[Bead Pages](../README.md) / bob-cli-yx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.cdx](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6v.cdx/README.md) · **Size:** medium
**Created:** 2026-12-15 09:45:29 EST · **Closed:** 2026-12-15 11:09:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/percent_o_tag_family.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-jf][2] | Related incident with a Git parent worktree in SASE checkout opening. Bob vault Git operations need an independent boundary. |
| related | [bead:bob-cli-jl][3] | The two Git root checks concern different programs. SASE external checkout discovery supplies the related failure mode for the vault fix. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jf/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jl/README.md

<!-- sase:links:end -->

## Description

Require an exact canonical vault root before any vault commit, sync or inline intake Git operation. Compare the resolved worktree top level with the canonical BOB_DIR, retaining symlinked roots and linked worktrees. Fail closed or treat a nested non-repository as non-Git with a clear local-only result. Test both the refusal and true-root success in a disposable fixture using only local remotes. Assert no change to enclosing index, commits or remote refs.

---

\## Bug

- **Location:** `src/native/ob.rs verify_bob_worktree and detect_git_worktree, src/native/prose/snapshot_write.rs VaultGit, src/native/highlights_ref/guard.rs git_status and inline intake`

Use only an isolated disposable parent Git repo with a local bare fixture remote and no network upstream. Seed its tracked branch and create a nested vault directory with no .git of its own. Give it the documented prose .gitignore and .gitattributes, an area and a prose child. Set BOB_DIR and -b to this nested directory and BOB_HIGHLIGHTS_INGEST_ON_CREATE=1. Run bob prose snapshot draft -m -w, then bob prose snapshot draft -s v1 -w. Check parent HEAD, index and bare remote. Observed on bob 0.9.1+17.g2a10fd6, commits a032cfc58, 8413d9dfa and 4cbe063ff. The directory passed --is-inside-work-tree even though --show-toplevel was its ancestor.

An unrelated repository receives vault files, history and pushes without the caller requesting that repository. Affects testing and real nested directories.

## Notes

[2026-12-15T16:09:46Z · bob-cli-z0.1] Fixed by epic bob-cli-z0 phase bob-cli-z0.1 (git_root_guard); the fix lands in that phase's commit. New ob::vault_git_root requires canonical BOB_DIR == canonical 'git rev-parse --show-toplevel' (dev/ino fallback; symlinked roots and linked worktrees pass). Used by ob::detect_git_worktree, ob::verify_bob_worktree (vault-sync refuses: 'not its own Git repository ... nothing committed or pushed'), ob::commit_paths (refuses before git add), collect_done git, highlights_ref guard git_status (new NotOwnRepository; ref doctor reports it), inline intake (PDF stays queued, not_a_worktree), and prose VaultGit (sync not_git + 'vault is not its own Git repository; kept locally, nothing committed'). Verified with tests/cli/vault_git_root.rs: disposable parent repo + local bare remote + nested vault, 'bob prose snapshot draft -m -w' then '-s v1 -w' with BOB_HIGHLIGHTS_INGEST_ON_CREATE=1 leave parent refs, index bytes, log and bare remote unchanged; vault-sync refuses; true-root, symlinked and linked-worktree vaults still commit/file/push. Both nested tests fail on the unfixed tree. just check and docs-check green.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yx: Prevent Bob vault Git writes and pushes from escaping to an enclosing repository [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.1][1] | Confirm bob-cli-yx still open before closing it per phase git_root_guard | 3 |
| read-by | [agent:bob-cli-z0.3][2] | Precedent: did phase z0.1 close its implemented task bead? | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.3/README.md

<!-- sase:referenced-by:end -->
