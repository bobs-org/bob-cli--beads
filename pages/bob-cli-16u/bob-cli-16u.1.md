# Bead: bob-cli-16u.1 — Bob task edits reach the running agent, and tagged tasks start in minutes

[Bead Pages](../README.md) / [bob-cli-16u](README.md) / bob-cli-16u.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.land`
**Created:** 2026-12-25 10:16:17 EST · **Closed:** 2026-12-26 06:20:21 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_task_live_updates.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md

<!-- sase:links:end -->

## Description

An edit to an Obsidian task replaces the text on its Bob bead and reminds the working agent once, and half of all #agent tags are admitted within 90 seconds, with no new sync conflicts.

## Notes

[2026-12-26T09:45:49Z · bob-cli-16u.1.land] INCIDENT, caused by the land agent: at 2026-12-26 04:41 EST a scratch test I ran from outside sase-bob's tests/ folder used tests/fakes/tick_world.World without the _isolate fixture of tests/conftest.py, so its fake ticks opened athena's real dispatch ledger. It added request 2e2645b0-a339-46d8-b9cd-cf3017d91bc5 ('Water the plants', bead bob-cli-1, held), its live_texts row, and one count for 2026-12-24. Compared with the 03:25 backup, no real request differs except by what the live ticks wrote. The row is inert: later ticks end ok and nothing can launch from it. The repair (backup, then only that row, tried on a copy) is proposed to Bryan in gate custom-788ff14a-4d43-429d-bb3e-9c83607e22cf; I did not edit the live ledger. Same kind of accident as bob-cli-16u.1.11 note 1, so the remaining work includes a guard in World itself.

[2026-12-26T09:54:14Z · bob-cli-16u.1.land] FOLLOW-UP TRIAGE by the land agent. NEW TASKS: bob-cli-17e monitor show hangs (.2 #2); 17f remove the update-only TaskTriage lock (.3 #2); 17g archive_reader test order (.4 #2); 17h delta latency flake (.3 #1); 17i question and completion e2e failures (.1 #2, .9 #3, part of .11 #5 and .13 #3); 17j Agent Card end time in UTC (.10 #2); 17k and 17l epic_liveness on athena and apollo (.14 #4 and #7); 17m SASE's own launch time and 17n reading the ignored-change log (both asked for by the plan). +1 ON EXISTING: bob-cli-jn (.1 #3, .4 #3), 11l (.4 #1), 11a, 126 and 132 (red sase-bob main: .7 #1, .8 #2, .9 #2, .11 #4, .13 #3). bob-cli-127 already has the research and capture e2e part of .11 #5. DECLINED: .1 #4 (three SASE tests failed once under load, two without a name; SASE's full CI has passed twice on 033ee5e010 since, so there is nothing to act on); .10 #3 (the task_settle README copy matches again since bob-cli-16k.1.8); .14 #2 (SASE writes sase_beads.md itself; the bob-cli-16l.1 lander declined the same report); .11 #2 (Bryan approved that ledger repair, and the ledger has schema 18). STILL EPIC WORK, in the landing tale: .4 #4 core pin, .5 #1 preview of a held claim, .14 #6 archived tasks with files, .12 #1 and .13 #1 plugins on the Mac (never confirmed during the rollout), and two breaks nobody had tied to the epic: 51d4d8e8c5 needs a job name that sase-bob's admission stubs lack (2 unit and 6 e2e tests), and sase d8810836ff moved names that one sase-bob test patches.

[2026-12-26T10:51:23Z · sase-24y] DISCOVERED ISSUE (found by sase-24y): the short lane and the tick's harvest race, and a fresh auto-launch turns into a human "Launch <bead>?" gate. It hit 2 of the 3 tags taken since the lane went live on athena (sase-24w and sase-24x, 2026-12-26 05:20 EST).

SEQUENCE. (1) Harvest lends the ledger lock for read_ahead and reads the project's beads into its RunReads. (2) The lane reserves, drafts, claims and grants a new tag. (3) Ledger.lent() names only requests that existed before the lending: `before.get(request.request_id, request) != request` is false for a new one, and its docstring says so. So Harvest._others_may_write never calls forget_beads. (4) Harvest then reaches the new request, does not find its bead in the old list, and _recheck_waiting_grant gets "bead changed". That is not a transient hold, so it revokes the grant and holds the request. (5) The next lane pass runs _recover_revoked_grants. The recheck is clean by now, so it sets gate_only=1 and stages the gate.

EVIDENCE. Grants at 05:20:26 and :28; the overlapping tick logged held=2 notes=2 harvest_ms=64275; both agent cards went to held, "bead changed", at 05:20:41; gates were created at 05:20:58 and :59; both ledger rows have gate_only=1. Only these two rows have it.

REPRODUCED at sase-bob 1fd077a in a scratch test under tests/ (removed again), with LaneWorld and a bead read that is cached for the run: held, "bead changed", grant revoked, then gated with gate_only. With requests created during the lending added to `changed`, the grant survives and no gate is staged. Another request of the same project changing in the same lending hides the bug, because that forgets the project's beads.

SUGGESTED FIX. Let lent() also return the requests that were created meanwhile, or forget their projects' beads in _others_may_write. As a second guard, read the bead again before _recheck_waiting_grant withdraws a grant for "bead changed", as _read_again does before an unproven alert. test_harvest_reads_again_what_the_lane_changed covers only a request that already existed.

[2026-12-26T11:20:21Z · bob-cli-16u.1.land--code] LANDED. The land agent read all 14 phases, their commits, and the CI runs. This turn fixed what was left, with the fix of note #3 added to the plan's six points:
(1) sase-bob: a done task is decided by its lane before any file is read, so an archived task with a picture no longer counts `deferred` every minute, and its run gets missed=0. (2) sase-bob: the admission stand-ins have a job name, and one test patches the names where sase d8810836ff put them. (3) sase-bob: World refuses to start on the real dispatch ledger. (4) bob-cli: a held version 2 claim shows its own change, not the edit as removed. (5) sase: the sase-core pin is 094cbc3d. (6) The Mac: Bob Ledger Tools 1.217.0 was deployed on 2026-12-25 at 19:30 EST and Obsidian was started at 19:36, so it runs there; another `bob plugins sync` copied nothing. (7) Note #3, sase-bob: Ledger.lent() now also names the requests that were made meanwhile, so harvest reads their beads again and does not withdraw a fresh grant. Reproduced first in tests/test_lane.py.
CHECKS. bob-cli and sase: `sase tool run check` passed (c9177b76, 915215e4); bob-cli `just docs-check` passed. sase-bob (02bb82f0): 95 known failures, each also failing before the change, the 3 of test_grant_harvest.py gone, none new. With sase-research-artifacts installed (bob-cli-11a), 13 were left in a run before fix 7. All 7 authority and 2 live cases with real SASE pass.
SERVERS. athena and apollo: intake on, last tick ok, doctor without warnings. Bryan approved the ledger repair, and athena shows no held request. The first two automatic starts from a tag took 122 and 120 seconds: over the target (half within 90 seconds, nine in ten within 2 minutes), but only two samples. sase-24w and sase-24x got a gate because of note #3.
NOT SEEN LIVE YET: a real edit that reaches an agent (0 texts sent so far), start times from more than two real tags, and the sase-bob fixes themselves, which reach the servers with their next `sase update`. A lane run woken by a vault sync was not confirmed either.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.land.md) | [bob-cli-16u.1](bob-cli-16u.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2224ef8`](https://github.com/bobs-org/bob-cli/commit/2224ef8193ccfc4d8490f1b67472d2ae7e222cd6) | fix(conflicts): show what a held claim does, not the edit it keeps | [bob-cli-16u.1](bob-cli-16u.1.md) | 2026-12-26 06:21:38 EST |
| bob-cli--plans | [`bob-cli--plans@5ad50db`](https://github.com/bobs-org/bob-cli--plans/commit/5ad50db07575c5d75889d428b73d2ac4da4e34b5) | docs(plans): mark the live updates of Bob tasks as done | [bob-cli-16u.1](bob-cli-16u.1.md) | 2026-12-26 06:24:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Epic notes and phase state for lane | 1 |
| read-by | [agent:bob-cli-16u.1.14][2] | See sibling phase notes and state for the rollout | 1 |
| read-by | [agent:bob-cli-16u.1.3][3] | Need the epic context for the admit phase | 1 |
| read-by | [agent:bob-cli-16u.1.7][4] | Epic state and sibling phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.7/README.md

<!-- sase:referenced-by:end -->
