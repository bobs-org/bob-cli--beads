# Bead: bob-cli-13o.3 — Install the new snipstop on athena, apollo, and the Mac

[Bead Pages](../README.md) / [bob-cli-13o](README.md) / bob-cli-13o.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13n.plan.md) · **Assignee:** `bob-cli-13o.3` · **Size:** small
**Created:** 2026-12-22 15:37:33 EST · **Closed:** 2026-12-22 16:55:48 EST
**Plan:** [202612/capture\_new\_snippet\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)

## Description

snipstop-rollout: install the landed snipstop on each machine and verify it with read-only and dry-run commands. It only installs and checks, so it ends without a commit.

## Notes

[2026-12-22T21:55:48Z · bob-cli-13o.3] Installed snipstop d9871b0a99dca7d916ca4bd9a9f0fe7ae7df2246 (main HEAD, CI green) on athena, apollo, and the Mac with cargo install --locked --git --rev; the Mac build used --jobs 2. All three were on be532a5 before. Checked on each machine, old binary against new on the same catalog: export reports authoring=1 and is otherwise the same (default, obsidian, and sase scopes); check --strict gives identical output and exit codes (default, sase, capture profile), and check --strict --json is identical for the two calls bob-snippets makes. publish --dry-run --json answers nothing_to_do, destination bbugyi200/dotfiles, repo_path ~/.local/share/chezmoi; the reply is byte-identical under env -i with only HOME and PATH=/usr/bin:/bin:/usr/sbin:/sbin. On the Mac, a read-only git ls-remote to GitHub also works in that bare environment with no SSH agent. Dotfiles HEAD, status, stash list, and catalog were unchanged by the checks. No snippet was saved, committed, or pushed, so a real publish push is still untested. Rollback: the same install command with --rev be532a5014c0695aa67bd875ac73cee590590ccc.

## Dependencies

- **Depends on:** [bob-cli-13o.2](bob-cli-13o.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13o.6](bob-cli-13o.6.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13o.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13o.3/README.md) | [bob-cli-13o.3](bob-cli-13o.3.md) | 0 |
