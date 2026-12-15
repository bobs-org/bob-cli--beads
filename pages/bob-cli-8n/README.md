# Bead: bob-cli-8n — Vault AGENTS.md still says the vault is actively synced by Obsidian Sync

[Bead Pages](../README.md) / bob-cli-8n

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.1p.cld` · **Size:** small
**Created:** 2026-10-16 20:01:07 EDT · **Closed:** 2026-11-04 16:48:03 EST

## Description

Line 5 of ~/bob/AGENTS.md (CLAUDE.md, GEMINI.md, QWEN.md, OPENCODE.md are @AGENTS.md shims) reads 'This repository is an Obsidian vault that is actively synced by Obsidian Sync.' Obsidian Sync is retired; bob vault-sync (git) is the only active engine (bob-vault-sync.service on athena/apollo, com.bbugyi.bob-vault-sync on the Mac). The surrounding guidance (inspect git status, don't revert unrelated changes, commit only your files) is still right; only the engine name and rationale should change to git sync, ideally pointing at bob vault-sync status --json. Root cause is precise: one stale sentence from commit 9df5ce48 (2026-05-30), written before the git-sync cutover.

---

\## Bug

- **Location:** `~/bob/AGENTS.md:5`

grep -n 'Obsidian Sync' ~/bob/AGENTS.md  # -> 5: ...actively synced by Obsidian Sync...

Agents working in the vault get a wrong mental model of how changes propagate (Obsidian Sync vs git auto-commit/push), which matters for conflict handling and for _conflicts/ recovery. Low severity.

## Notes

[2026-11-04T21:48:03Z · bob-cli-h8.4] Fixed by vault-commit-guard: ~/bob/AGENTS.md line 5 now names git/bob vault-sync (no Obsidian Sync) and the commit line forbids /sase_git_commit; committed by vault-sync as a5a8d6561 and pushed (local==remote 43687b000)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8n: Vault AGENTS.md still says the vault is actively synced by Obsidian Sync [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-h8.land][2] | Check status of task beads the epic was meant to close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md

<!-- sase:referenced-by:end -->
