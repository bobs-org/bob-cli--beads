# Bead: bob-cli-59 — Bare bob plugins sync from a SASE worktree deploys the canonical checkout

[Bead Pages](../README.md) / bob-cli-59

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-56.land` · **Size:** small
**Created:** 2026-10-07 11:09:51 EDT · **Closed:** 2026-10-07 16:07:59 EDT

## Description

Proposed by bob-cli-56.2 note #1 while landing the Task Link lane toggle.

Root cause: `bob plugins sync` resolves the plugins repo through `plugins_dir()` in `src/native/env.rs` (`BOB_PLUGINS_DIR`, otherwise `~/projects/github/bobs-org/bob-plugins`) and `src/native/plugins/git.rs` runs `git pull` on that checkout before copying managed files into the vault. A SASE phase edits the linked worktree from `sase repo open bob-plugins`. A bare sync does not look at that worktree, so it deploys whatever the canonical checkout pulls, including an older sibling plugin another phase has already deployed.

Observed on 2026-10-07 during bob-cli-56: a bare sync rolled vault ledger-tools 1.34.0 back to 1.33.0. The phase restored that deployment from the sync backup and redeployed navigation-hotkeys only with `--repo` and `-p`.

bob-cli-4g mentions syncing from the opened linked checkout as a verification step for a harness migration. It is not this defect.

Active epics bob-cli-28, bob-cli-3j, and bob-cli-52 do not own plugins sync. bob-cli-56 is closing and does not change sync.

Fix: when the current directory is inside a bob-plugins checkout that is not the resolved repo, abort before pull or copy and tell the caller to pass `--repo` to that checkout (and `-p` when only one plugin should move). Say the same thing in bob-plugins `AGENTS.md`, which currently says only to run `bob plugins sync`. A normal sync from outside a plugins checkout keeps today's default.

---

\## Bug

- **Location:** `src/native/env.rs plugins_dir and src/native/plugins/git.rs`

From a SASE linked bob-plugins worktree that is ahead of ~/projects/github/bobs-org/bob-plugins, deploy one plugin with `bob plugins sync --repo <worktree> -p <id>`, then run bare `bob plugins sync` with no `--repo`. The second command git-pulls the canonical checkout and copies its managed files over the vault, reverting the plugin the worktree just deployed. bob-cli-56.2 saw ledger-tools go from 1.34.0 back to 1.33.0 this way.


Concurrent epic phases clobber each other's vault deployments. The vault copy is what Obsidian loads, so a sibling plugin silently reverts while the worktree commit stays correct.

## Notes

[2026-10-07T20:07:59Z · bob-cli-5k.6] Guard landed: bare bob plugins sync from a foreign bob-plugins checkout refuses (exit 2) before any pull or copy, in dry-run too; explicit --repo, resolved-checkout cwd, and unrelated cwd unchanged. Verified with 4 new CLI tests in tests/cli/plugins.rs plus docs/plugins.md and bob-plugins AGENTS.md (commit 856afc9); lib 1896 passed, cli 1163/1164 (sole failure is the pre-existing DISPLAY/xclip env failure, reproduced on clean base).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-59: Bare bob plugins sync from a SASE worktree deploys the canonical checkout [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-56.land][1] | Confirm the sync bug task is ready | 2 |
| read-by | [agent:bob-cli-5k.6][2] | need bug details | 1 |
| read-by | [agent:research.0e.cdx][3] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][4] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-56.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5k.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->
