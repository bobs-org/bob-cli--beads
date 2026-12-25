# Bead: bob-cli-16u.1.2 — Turn on the note queue

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.2` · **Size:** small
**Created:** 2026-12-25 10:16:18 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

queue: in chezmoi, set notes.servers after checking all three machines, so servers queue note changes for the Mac instead of writing them.

## Notes

[2026-12-25T15:25:08Z · bob-cli-16u.1.2] Step 1 checked 2026-12-25 10:21-10:23 EST: athena and apollo run bob 0.10.0+253.g5284715, the Mac +259.g8996147, with no change to queue, sync, config or agent code between them. Both servers show the Mac enrolled (i-8e4cfd0ba9c7) for anchor_task, claim_task, edit_task, insert_reading and refuse_task v1, pending 0; bob conflicts is empty on all three; chezmoi has no local drift on any of them. Step 2: notes.servers is uncommented in chezmoi. The Mac sleeps with its lid closed, so a monitor applies the config there first, then on athena and apollo. Left: confirm step 3 after the apply, then close.

## Dependencies

- **Blocks:** [bob-cli-16u.1.11](bob-cli-16u.1.11.md) ◐ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.2.md) | [bob-cli-16u.1.2](bob-cli-16u.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@0bd0439`](https://github.com/bbugyi200/dotfiles/commit/0bd04397d5ec46a7c4c7ba9f78791d730043011e) | feat(bob): turn on the note queue for athena and apollo | [bob-cli-16u.1.2](bob-cli-16u.1.2.md) | 2026-12-25 10:29:39 EST |
