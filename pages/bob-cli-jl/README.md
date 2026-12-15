# Bead: bob-cli-jl — sase repo open reuses an external destination that is only a directory inside the host checkout (\_is\_valid\_git\_repo has no ceiling)

[Bead Pages](../README.md) / bob-cli-jl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-jf.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-jf.1.land/README.md) · **Size:** small
**Created:** 2026-11-10 08:12:23 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-jf][1] | Same root-cause class (Git discovery climbing into the host checkout); the jf.1.2 guard fixed linked/sidecar paths and added the is_worktree_root probe to reuse here |
| related | [bead:bob-cli-yx][2] | The two Git root checks concern different programs. SASE external checkout discovery supplies the related failure mode for the vault fix. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jf/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yx/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-jf.1.2 (note #1) while implementing the SASE checkout-identity guard (sase commit a14bffcdbf, "fix(workspaces): guard Git mutations and pushes by checkout identity"). Triaged and independently reproduced by the bob-cli-jf.1 lander.

\## What is wrong

`sase repo open <external ref>` decides whether to reuse its destination with `src/sase/main/repo_open_external.py::_is_valid_git_repo`. On sase origin/master (a14bffcdbf) that check runs `git rev-parse --is-inside-work-tree` in the destination with no `GIT_CEILING_DIRECTORIES` and no root comparison. External destinations live under `<host>/sase/repos/external/...`, inside the host checkout. If the destination exists without its own `.git` (an empty or half-created directory, or a failed clone remnant), Git walks up to the host repo and the check returns true. `repo open` then reuses the path (line ~322) and prints it, so agents read, edit, and commit in what is really the host repository. That is the same root-cause class as the bob-cli-jf incident. The new push guard (`require_push_identity` → `require_worktree_root`) now refuses pushes from such a path, but local edits and commits still land in the host checkout.

\## Reproduction (lander, 2026-11-10)

\```
git init -q host && mkdir -p host/sase/repos/external/gh/example/child
cd host/sase/repos/external/gh/example/child
git rev-parse --is-inside-work-tree      # true  (what _is_valid_git_repo checks)
git rev-parse --show-toplevel            # <...>/host  (the enclosing host)
GIT_CEILING_DIRECTORIES=$(dirname $PWD) git rev-parse --show-toplevel   # fatal: not a git repository
\```

\## Fix

Replace `_is_valid_git_repo` (all three call sites: reuse at ~322 and the temp/dest checks in `_atomic_external_clone` at ~424/~429) with the shared bounded probe `sase._git_worktree.is_worktree_root`, which a14bffcdbf added for linked and sidecar materialization. Optionally, match `ensure_git_clone_at` by removing an empty non-worktree destination and cloning fresh. Keep the existing "exists but is not a valid repository" error for nonempty non-worktree paths. Add a real-Git regression test: an empty or nonempty destination nested in a host repo is not reused, and the host's refs, origin, and index stay unchanged. Run the sase verification its `lint_and_test.md` memory prescribes.

---

\## Bug

- **Location:** `sase repo: src/sase/main/repo_open_external.py::_is_valid_git_repo`

git init -q host && mkdir -p host/sase/repos/external/gh/example/child && cd host/sase/repos/external/gh/example/child && git rev-parse --is-inside-work-tree (prints true; show-toplevel is the host). _is_valid_git_repo returns True, so sase repo open reuses the path.


An external repo open can hand agents a path whose Git operations mutate the host bob-cli checkout (local commits and edits); pushes are now refused by the a14bffcdbf push guard.

## Notes

[2026-11-17T16:12:12Z · 1dh] 2026-11-17 triage: a sase-tool bug filed in bob-cli; still present on sase origin/master (repo_open_external.py:446). Needs a fix in the sase repo.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jl: sase repo open reuses an external destination that is only a directory inside the host checkout (_is_valid_git_repo has no ceiling) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6v.cdx][1] | Check whether the repository root check affects Bob vault sync or a separate SASE workspace command | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6v.cdx/README.md

<!-- sase:referenced-by:end -->
