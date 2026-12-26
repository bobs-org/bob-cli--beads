# Bead: bob-cli-16u.1.1 — Make the dispatch tick cheap

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.1` · **Size:** medium
**Created:** 2026-12-25 10:16:18 EST · **Closed:** 2026-12-25 14:45:56 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

harvest: in sase-bob, open each project's bead store once per run, read the agent index once per run, and report how long every stage took.

## Notes

[2026-12-25T19:45:18Z · bob-cli-16u.1.1] For later phases: the slow agent read was not the name lookup but the full-history query behind host completion (about 1.8 s per agent, the same for one agent as for eight). So this phase also adds a small additive function to sase, sase.agent.host_completion.observe, which reads many agents and research clans together. sase-bob uses it when the installed sase has it and otherwise looks up one agent at a time, so the bead-store saving works at once and the agent-index saving starts when the installed sase includes observe. Land sase-bob before or together with sase: sase's symvision lint wants sase-bob to reference observe. A stage that writes to a bead store must go through the run-scoped SaseBeads (or call RunReads.forget_beads) so later stages see the write.

[2026-12-25T19:45:27Z · bob-cli-16u.1.1] PROPOSED FOLLOW-UP: sase-bob e2e has 4 failures on the unmodified base — with an unedited sase-bob 20bbfc9, sase 87312d3816 and a current debug bob, tests/e2e/test_questions.py::test_a_question_closed_without_an_answer_fails_then_recovers (both cases) and two tests in tests/e2e/test_real_sase_completion.py (failed finalizer with return, legacy completion switch) expect a failed card but the request stays launched or queued. Found no bead that tracks them.

[2026-12-25T19:45:36Z · bob-cli-16u.1.1] PROPOSED FOLLOW-UP: sase tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful fails on the unmodified base in an agent checkout whose local config is not trusted — the trust warning takes the place of the text it asserts. In a live checkout it also takes about 105 s instead of 1 s. Found no bead that tracks it.

[2026-12-25T19:45:45Z · bob-cli-16u.1.1] PROPOSED FOLLOW-UP: three sase tests failed once in a full check and pass when run alone, with and without this change — two in tests/ace/tui/test_kill_and_edit_launch_barrier_mount.py and tests/test_cmdsub_source_provenance.py::test_disabled_region_in_source_stays_literal. Likely order- or load-dependent. Found no bead that tracks them.

[2026-12-25T19:45:56Z · bob-cli-16u.1.1] One tick now opens each project bead store once for reads and reads the agent index once. Verified by tests: five live requests in two projects open two stores and read the index once; a write in one stage is visible in the next; one broken store leaves the other project's cards unchanged; the next run starts over; an older sase gives the same cards. A launch, the closing of a dropped card's bead and a first unproven alert read again just before they act, which costs extra reads only then. The tick result, log line and last_tick carry per-stage milliseconds, stores_opened, stores_failed and index_reads, without titles. On the real index 7 agents gave identical results shared and single, 6.7 s against 12.4 s. No live tick was timed. Checks: sase-bob check 2832 passed, 13 failed, all 13 also fail on the clean base (7 in test_reactions, see bob-cli-126; 6 in test_macro_workflow, see bob-cli-132). sase-bob e2e 97 passed, 6 skipped, 4 failed, the same 4 fail on the clean base. sase check 35593 passed, 4 failed: 1 fails on the clean base and 3 pass when run alone on both trees. Docs updated in sase-bob docs/dispatch.md and sase host-completion.md.

## Dependencies

- **Blocks:** [bob-cli-16u.1.8](bob-cli-16u.1.8.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.1/README.md) | [bob-cli-16u.1.1](bob-cli-16u.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-16u.1.11][2] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.14][3] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.8][4] | Check sibling phase notes for the live phase | 1 |
| read-by | [agent:bob-cli-16u.1.9][5] | Sibling phase notes that this phase builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
