# Bead: bob-cli-16u.1.14 — Drill, roll out and document

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.14

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.14` · **Size:** medium
**Created:** 2026-12-25 10:16:25 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

prove: run the end-to-end drills on scratch data, switch each part on in order, measure real start times, and finish the docs and accepted memory records.

## Notes

[2026-12-26T01:32:34Z · bob-cli-16u.1.14] PROGRESS (drill, docs and records done; rollout waits for an install): all six drills pass on scratch vault clones and a throwaway bead store with real SASE and bob (sase-bob tests/e2e/test_real_sase_live.py). They found one bug, fixed with this turn: marking a task done made bob report its open requirements as met, so the agent got a wrong second note. Both ledgers were migrated 14 -> 18 as copies without losing a row. athena and apollo still run sase-bob 20bbfc9, from before this epic, so live updates and the short lane are off on both; a gate proposes `sase update` for them, and its follow-up turns the switches on, measures start times and closes this phase. bob-cli check and docs-check pass. The sase-bob check has 97 failures and errors, the same tests as on the clean base 4f6c76c (tracked by bob-cli-126, bob-cli-132, bob-cli-11a).

[2026-12-26T01:32:44Z · bob-cli-16u.1.14] PROPOSED FOLLOW-UP: refresh the generated note sase/memory/sase_beads.md in bob-cli — `sase memory init` adds a newer paragraph about canceled beads that master does not have yet; left out here because this epic authorizes only its two decision records.

[2026-12-26T08:48:32Z · bob-cli-16u.1.14--3] PROGRESS (rollout steps 1 and 2 of 4 done, athena): live updates have been on since 2026-12-26 03:30 EST and the short lane since 03:42 EST. Every dispatch tick since then ended ok, nothing tripped or was blocked, and no text or note has had to be sent yet. The lane ran once, cleanly, when the scheduler restarted and has skipped since because no vault sync has changed an agent's task. apollo is next: live updates first, then the lane.

[2026-12-26T08:48:39Z · bob-cli-16u.1.14--3] PROPOSED FOLLOW-UP: the scheduler job epic_liveness fails on every run on athena, about once a minute since at least 2026-12-25 19:05 EST — its log says 'gh_bbugyi200__fleet: recovery is disabled: recovery activation project_id gh_bbugyi200__tailnet does not match gh_bbugyi200__fleet', so the fleet project kept a recovery record under its old name. Older than this rollout and not caused by it; belongs to sase.

## Dependencies

- **Depends on:** [bob-cli-16u.1.12](bob-cli-16u.1.12.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.13](bob-cli-16u.1.13.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.3](bob-cli-16u.1.3.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md) | [bob-cli-16u.1.14](bob-cli-16u.1.14.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`bf3150c`](https://github.com/bobs-org/bob-cli/commit/bf3150c3e33c5e126f0da3f714aaa61f4b23b766) | docs(agents): record how task edits reach a bead and explain the switches | [bob-cli-16u.1.14](bob-cli-16u.1.14.md) | 2026-12-25 20:33:27 EST |
| chezmoi | [`chezmoi@12c7740`](https://github.com/bbugyi200/dotfiles/commit/12c7740ff7ca34c9e263859a9eca2a267b749b17) | feat(athena): turn on live task updates for the Bob dispatch | [bob-cli-16u.1.14](bob-cli-16u.1.14.md) | 2026-12-26 03:29:31 EST |
| chezmoi | [`chezmoi@5012e2d`](https://github.com/bbugyi200/dotfiles/commit/5012e2dbcf2b04b88fa0cca21dde6c220acd9d56) | feat(athena): turn on the short lane for the Bob dispatch | [bob-cli-16u.1.14](bob-cli-16u.1.14.md) | 2026-12-26 03:41:26 EST |
| chezmoi | [`chezmoi@74a03b5`](https://github.com/bbugyi200/dotfiles/commit/74a03b5c2102c9e48acc9c0af46dd3b2821c4264) | feat(apollo): turn on live task updates for the Bob dispatch | [bob-cli-16u.1.14](bob-cli-16u.1.14.md) | 2026-12-26 03:49:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.13][1] | Check what the plugin phase deployed and what the rollout phase expects from quiet | 1 |
| read-by | [agent:bob-cli-16u.1.14][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-16u.1.14--1][2] | Resume rollout after the update gate: need notes, decisions and remaining scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md

<!-- sase:referenced-by:end -->
