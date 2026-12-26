# Bead: bob-cli-16u.1.2 — Turn on the note queue

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.2` · **Size:** small
**Created:** 2026-12-25 10:16:18 EST · **Closed:** 2026-12-25 11:19:46 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

queue: in chezmoi, set notes.servers after checking all three machines, so servers queue note changes for the Mac instead of writing them.

## Notes

[2026-12-25T15:25:08Z · bob-cli-16u.1.2] Step 1 checked 2026-12-25 10:21-10:23 EST: athena and apollo run bob 0.10.0+253.g5284715, the Mac +259.g8996147, with no change to queue, sync, config or agent code between them. Both servers show the Mac enrolled (i-8e4cfd0ba9c7) for anchor_task, claim_task, edit_task, insert_reading and refuse_task v1, pending 0; bob conflicts is empty on all three; chezmoi has no local drift on any of them. Step 2: notes.servers is uncommented in chezmoi. The Mac sleeps with its lid closed, so a monitor applies the config there first, then on athena and apollo. Left: confirm step 3 after the apply, then close.

[2026-12-25T16:19:33Z · bob-cli-16u.1.2--1] PROPOSED FOLLOW-UP: sase monitor show hangs on a finished monitor — on athena, 2026-12-25 11:17-11:20 EST, "sase monitor show haq4tq7kp241" printed nothing and was killed at 120s and 30s with --all-lines, and at 25s without it. The monitor had completed with 4 KiB of output; its lines were readable in the run artifacts. Cause not looked into.

[2026-12-25T16:19:46Z · bob-cli-16u.1.2--1] Note queue is on. The monitor log shows the applied config with notes.servers: [athena, apollo] on the Mac 10:55:21, athena 10:55:24, apollo 10:55:27 EST (chezmoi 0bd04397). Rechecked 11:17-11:20 EST on athena and apollo: key in ~/.config/bob/config.yml, no chezmoi drift, note_queue active, Mac enrolled (i-8e4cfd0ba9c7) for all five change types, pending 0, last_error none, bob conflicts empty. The Mac was asleep again at the recheck, so its state rests on the monitor log. No change has gone through the queue yet: no athena.jsonl or apollo.jsonl, and the only queue( commit is the 2026-12-23 enrollment. So delivery on the Mac is not yet seen live.

## Dependencies

- **Blocks:** [bob-cli-16u.1.11](bob-cli-16u.1.11.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.2.md) | [bob-cli-16u.1.2](bob-cli-16u.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@0bd0439`](https://github.com/bbugyi200/dotfiles/commit/0bd04397d5ec46a7c4c7ba9f78791d730043011e) | feat(bob): turn on the note queue for athena and apollo | [bob-cli-16u.1.2](bob-cli-16u.1.2.md) | 2026-12-25 10:29:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.14][2] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.8][3] | Check sibling phase notes for the live phase | 1 |
| read-by | [agent:bob-cli-16u.1.9][4] | Sibling phase notes that this phase builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
