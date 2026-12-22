# Bead: bob-cli-13o.2 — Add the guarded snipstop publish command

[Bead Pages](../README.md) / [bob-cli-13o](README.md) / bob-cli-13o.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13n.plan.md) · **Assignee:** `bob-cli-13o.2` · **Size:** medium
**Created:** 2026-12-22 15:37:32 EST
**Plan:** [202612/capture\_new\_snippet\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)

## Description

snipstop-publish: in the snipstop repo, add an idempotent publish command that commits only the catalog file and pushes only when every waiting commit is snippets-only, reporting published, held, or nothing_to_do with a reason.

## Notes

[2026-12-22T21:28:49Z · bob-cli-13o.2] For snipstop-rollout and the Mac phases: (1) JSON contract is docs/wire-contract.md "Publishing replies". Fields beyond the plan: triggers, waiting_commit_count, git_output, repo_path, apply_error. (2) --expect means "nothing else may have changed", so naming a snippet that is already committed is fine. Pass a suffix trigger as --expect=--. (3) `--all` also pushes every waiting commit, so a [Commit all edits] button should run `publish --all --no-push` and then a plain `publish`; [Push all N] is `publish --all` with N = waiting_commit_count. (4) On card open, a non-empty `triggers` or a held dry run means a save would not publish by itself. (5) commit is null while the catalog has uncommitted changes, so it tells whether a held save is committed. (6) Network, hooks, and rebasing share a 75 s budget, inside the app limit of 90 s. A dry run took about 40 ms on athena. (7) No real push to GitHub was made; the SSH options were only tried with a read-only ls-remote.

[2026-12-22T21:28:55Z · bob-cli-13o.2] PROPOSED FOLLOW-UP: snippets added on two machines at the same alphabetical spot hold as rebase_conflict — Git sees neighbouring new lines as a text conflict, so publish undoes the rebase and holds until someone rebases by hand, and the planned receipts have no button for it. publish already works out which entries changed, so it could reapply them to the newer catalog with snipstop's own editor. Reproduced on a throwaway copy of the dotfiles (zqz here, zzfar there).

## Dependencies

- **Depends on:** [bob-cli-13o.1](bob-cli-13o.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13o.3](bob-cli-13o.3.md) ◐ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13o.4](bob-cli-13o.4.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13o.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.2.md) | [bob-cli-13o.2](bob-cli-13o.2.md) | 0 |
