# Bead: bob-cli-16u.1.11 — A short lane for new tags and edits

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.11` · **Size:** medium
**Created:** 2026-12-25 10:16:23 EST · **Closed:** 2026-12-25 18:01:19 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

lane: in sase-bob, run new tags and live updates in their own job woken by the marker, confirm after 10 seconds and one completed sync, and measure tag-to-admission time.

## Notes

[2026-12-25T23:00:51Z · bob-cli-16u.1.11] INCIDENT, caused by this phase: from 17:23 EST on 25 December, #agent dispatch on athena stood still. A test of mine called monkeypatch.undo(), which also took back the test sandbox, so its last tick (with fake bob, beads, gates and launcher) opened the real ledger in ~/.sase/bob_sase and migrated it from schema 14 to an unreleased 17. The installed sase-bob refuses a newer ledger, so dispatch_tick has failed every minute since. No request row was changed: none has a time from the test. The vault had no tagged task when checked, so nothing old can start. A repair script (backup, then back to schema 14 exactly) works on a copy and is proposed to Bryan through a gate; I did not write to the live ledger. The test is fixed, and tests/conftest.py now keeps the sandbox even when a test undoes its patches.

[2026-12-25T23:00:57Z · bob-cli-16u.1.11] PROPOSED FOLLOW-UP: athena's dispatch ledger needs the repair from the gate before the next sase-bob install — while it is on the wrong schema 17, dispatch stands still, and migration 18 of the new release fails with "duplicate column name: arrived_at". If the gate was not approved, do this first. Check with `sase bob dispatch status`.

[2026-12-25T23:01:02Z · bob-cli-16u.1.11] HANDOFF for prove: (1) Reinstall sase-bob on each host first; only that adds the script bob-sase-dispatch-lane. (2) Turn the lane on in each host's sase config: axe.routines.bob_dispatch_lane.jobs.dispatch_lane.enabled: true. (3) Its trigger watches ~/.local/state/bob-cli/agent-tasks-changed; a host with XDG_STATE_HOME must name its own path. (4) settle_seconds is now 10 by default, also without the lane; 60 brings the old pace back. (5) Not measured live: the 90 s and 2 min targets were only tested on a fake clock. `sase bob dispatch status` shows the start times once tags have run, and doctor warns as dispatch.start_times from 10 starts on. (6) The upstream phase quiet took ledger v17, so this one is v18. (7) docs/dispatch.md still says "per TaskTriage pass" about core admission, as phase 3 noted.

[2026-12-25T23:01:08Z · bob-cli-16u.1.11] PROPOSED FOLLOW-UP: sase-bob main is red with a source-built sase — 53 failed and 44 errors in test_harvest (77), test_reactions (10), test_macro_workflow (6), test_draft (2) and test_grant_harvest (2), the same 97 before and after this phase; bob-cli-126, bob-cli-132 and bob-cli-11a track parts of it.

[2026-12-25T23:01:13Z · bob-cli-16u.1.11] PROPOSED FOLLOW-UP: 18 sase-bob e2e tests fail the same way on the clean base 880bed8 with source sase 033ee5e010 — test_real_sase_authority (6: _AdmissionRuntime has no attribute name), research delivery (4), completion (2), questions (2), and blocks, instructions, privacy and routes (1 each); most of them get mode direct where they want research.

[2026-12-25T23:01:19Z · bob-cli-16u.1.11] sase-bob: harvest lends out the ledger lock between agents, with a turn lock so that waiters are served and a second lock that keeps two ticks apart; new job bob-sase-dispatch-lane (disabled) with an fs trigger on Bob's marker; a tag counts after 10 s and a whole vault sync, or 60 s when bob cannot say; ledger v18 records arrival and admission; dispatch status and doctor report start times. Tested: the four cases of the plan, plus lane and tick in two threads on the real lock. ruff and mypy are clean. sase tool run check still exits 1, with the same 97 failures as the clean base and no new one; e2e with a debug bob adds no failure either (6 more research and 3 capture tests fail that I did not run on the base; capture needs an unset variable). Not verified: the lane on a live host, and the 90 s target. A test of mine moved athena's live dispatch ledger to an unreleased schema, and dispatch there stands still until the repair gate is approved; see the notes.

## Dependencies

- **Blocks:** [bob-cli-16u.1.12](bob-cli-16u.1.12.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.2](bob-cli-16u.1.2.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.5](bob-cli-16u.1.5.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.6](bob-cli-16u.1.6.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.9](bob-cli-16u.1.9.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md) | [bob-cli-16u.1.11](bob-cli-16u.1.11.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Confirm it closed | 3 |
| read-by | [agent:bob-cli-16u.1.12][2] | Hand-off notes on the short lane | 1 |
| read-by | [agent:bob-cli-16u.1.13][3] | Check whether the lane phase also adds ledger v17 | 2 |
| read-by | [agent:bob-cli-16u.1.14][4] | Rollout needs what this phase shipped and left off | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.12/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.13/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md

<!-- sase:referenced-by:end -->
