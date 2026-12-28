# Bead: bob-cli-195.1 — A closed after link that finishes the waiting task

[Bead Pages](../README.md) / [bob-cli-195](README.md) / bob-cli-195.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-195.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.plan.md) · **Assignee:** `bob-cli-195.1.land`
**Created:** 2026-12-27 23:04:01 EST · **Closed:** 2026-12-28 12:24:56 EST
**Plan:** [202612/closed\_after\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/closed_after_links.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md

<!-- sase:links:end -->

## Description

When a task is finished through Bob, every open task linked to it with a "closed after" label finishes with it, or says why it stays open. Reports made by agents for Bob tasks get that label by default.

## Notes

[2026-12-28T17:24:56Z · bob-cli-195.1.land] Landed. All eight phases are done and match the plan and its three reviewer decisions (cancelled target stays open, question reports stay plain, decision record written). No phase used a NO COMMIT note.

VERIFIED
- Read the planner, guards, words, capture hook, Accept, ref create -R, close-after command, plugin API, cycler calls and undo, picker, Agent Card and Mac decoding in the epic's commits: bob-cli d149711e7, 110867466, 7b361508f, dfed65d12, d0d1c4a47, 34d1ae7c6; bob-plugins c03be146, 1054c0df; bob-mac-capture 16060aa9; chezmoi 6dbaf56c. The close_after vectors are byte-identical in all four copies.
- Throwaway vaults with the installed 34d1ae7c6 build and the real config, 14 of 14 checks: capture dry run and live close with a shared minute, reopened report survives reconcile, close-after repair and idempotent second run, task_not_done refusal, Agent Card preview, implemented by holds until the replacement is done, cancel, adding to a done task, planned_today hold, and an ordinary close. Accept, ref create -R and Pomodoro closes were not rerun by hand; their CLI tests are in the green CI run.
- CI (Linux) is green on 34d1ae7c6. 172 plugin tests from a clean export: 171 passed, 1 skipped. build:check passed. bob-host-currency passes on athena, apollo and mac, and both settings are live on apollo.
- Not run by me: a new full just check, because this landing changed no code.

INTEGRATION
No commit from outside the epic has landed in bob-cli, bob-plugins or bob-mac-capture since its first commit, so nothing needed adapting. bob-cli-19i.1 (REF walk group), still in progress, builds on this label.

FOLLOW-UPS (none caused by this epic, all matched existing beads, no new tasks)
- 195.1.2 #1 and 195.1.6 #3, completion deadline test: noted on active epic bob-cli-3j.
- 195.1.3 #1, Git shim ETXTBSY in locked_tests.rs: +1 on bob-cli-5l, which reopened it.
- 195.1.5 #1 and 195.1.6 #2, plugin task-tag parity: +1 on bob-cli-18x and bob-cli-10f.
- 195.1.6 #1, editor CPU limits: +1 on bob-cli-w5 and bob-cli-176.
- Found while landing: bob-mac-capture master run 52299630108 on 16060aa9 failed on two tests. The identical tree passed snapshot run 52293208586. +1 on bob-cli-16x, noted on bob-cli-18s.1.
- bob-cli's macOS workflow was already red before the epic (bob-cli-14e). Its run on 34d1ae7c6 was cancelled, so the macOS test suite has not confirmed these commits. The Mac build workflow passed on d0d1c4a47 and 34d1ae7c6.

No epic-symbol entries. This repository has no symvision recipe.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-195.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.land/README.md) | [bob-cli-195.1](bob-cli-195.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@38a16b9`](https://github.com/bobs-org/bob-cli--plans/commit/38a16b9203abda61cb50fd058b177283bd1de261) | docs(plans): mark the closed after links epic done | [bob-cli-195.1](bob-cli-195.1.md) | 2026-12-28 12:25:52 EST |
