# Bead: bob-cli-16u.1.13 — Stop committing heartbeats

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.13

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.13` · **Size:** small
**Created:** 2026-12-25 10:16:24 EST · **Closed:** 2026-12-25 17:26:14 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

quiet: in sase-bob, write observed_at together with another change or every ten minutes instead of on every tick.

## Notes

[2026-12-25T22:25:40Z · bob-cli-16u.1.13] HANDOFF for prove: before sase-bob on athena or apollo moves past this change, run `bob plugins sync` on the Mac (and check any other device that shows chips). Athena's vault copy of bob-ledger-tools has the 25-minute rule (AGENT_CHIP_CHECKING_AFTER_MS = 25 * 60 * 1000), but the Mac was offline for both tries, so its copy is NOT confirmed. With the old 3-minute rule every quiet agent there reads Checking. Until then bob_sase.dispatch.heartbeat_seconds: 0 keeps the old write on every tick. Athena's sase-bob is an editable install of the primary checkout, so a fast-forward of that checkout switches this on.

[2026-12-25T22:25:47Z · bob-cli-16u.1.13] HANDOFF for lane (bob-cli-16u.1.11): this takes ledger schema v17 (requests.note_observed_at and note_facts). A migration in the lane phase must be v18, and tests/test_ledger.py pins the version.

[2026-12-25T22:25:54Z · bob-cli-16u.1.13] PROPOSED FOLLOW-UP: sase-bob check is still red on the unmodified base 880bed8 with source-built sase 033ee5e010 and sase-core 094cbc3d — the same 97 test IDs fail or error there as with this phase (77 in test_harvest, 10 in test_reactions, 6 in test_macro_workflow, 2 in test_draft, 2 in test_grant_harvest). In e2e, test_questions::test_a_question_closed_without_an_answer_fails_then_recovers and the setup of test_real_sase_plans, _completion and _research also fail on both trees with the installed bob. bob-cli-126, bob-cli-132 and bob-cli-11a track parts of it; already noted on bob-cli-16u.1.8 and .1.9.

[2026-12-25T22:26:14Z · bob-cli-16u.1.13] sase-bob writes observed_at with news (state, reason, progress, gate, return, or a run fact that differs) or when the last one written is bob_sase.dispatch.heartbeat_seconds old: default 600, 0 writes every tick as before. The note's last sighting and facts are kept in ledger v17; every tick still looks up every agent and moves the ledger's updated_at. Verified: 12 whole-tick tests (an hour of quiet = 6 writes, news and new states at once, a lost agent noticed on the next tick, a failed write tried again); a real bob on a scratch vault: 25 quiet minutes change one file, at minutes 10 and 20; 11 planted bugs all caught. Full sase tool run check: ruff, mypy and coverage pass (91.66%), 2996 tests pass; the 97 that fail or error are exactly those of the clean base 880bed8. 25-minute rule confirmed in the plugin deployed on athena; NOT confirmed on the Mac, which was offline (see HANDOFF for prove). Not run against the live vault.

## Dependencies

- **Depends on:** [bob-cli-16u.1.10](bob-cli-16u.1.10.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16u.1.14](bob-cli-16u.1.14.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.9](bob-cli-16u.1.9.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.13/README.md) | [bob-cli-16u.1.13](bob-cli-16u.1.13.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.13][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-16u.1.14][3] | Rollout needs what this phase shipped and left off | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.13/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md

<!-- sase:referenced-by:end -->
