# Bead: bob-cli-122.8 — Prove one task runs on apollo

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.8` · **Size:** small
**Created:** 2026-12-21 16:10:20 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

smoke: apply the config in order and follow a hand-typed apollo task from tag to return. It only deploys and observes, so it ends without a commit.

## Notes

[2026-12-22T02:12:22Z · bob-cli-122.8] Deploy done, live test pending Bryan. Applied chezmoi 4204f090 in order: athena (already applied 21:05 EST when I looked), Mac, apollo. Apollo needed `sase scheduler restart`: a running bob_dispatch routine does not pick up a newly enabled job (it kept jobs=[] for over a minute after the apply). First apollo intake run recorded its baseline at 2026-12-22T02:09:31Z with 0 tags, outcome no_op/quiet, no errors. Then `sase bob dispatch handoff --apply` switched apollo from gate to approved (status ok). Run it with SASE_FEATURE_FLAGS unset: agents inherit a flag snapshot that still said approved_launch=false. Doctor: 0 errors, 0 warnings on both hosts. Baseline before the live test: athena ledger 26 requests (newest bob-cli-129), apollo ledger 0. Dry run in a throwaway vault, on both hosts, for body, cash, job and love: a fence naming apollo WITH recipe text would launch on apollo and is skipped by athena; a plain task is the reverse. athena to apollo fleet link: hello failed, credential_expired.

[2026-12-22T02:12:29Z · bob-cli-122.8] PROPOSED FOLLOW-UP: sase-bob rejects a fence that names a machine but has no recipe, and one such task fails the whole requests read. bob reports it as state=present, text="" (documented in bob-cli docs/agents.md and sase_blocks.rs), but sase-bob f7aca8a src/bob_sase/models.py:841 requires non-empty text, so RequestsReport raises "requests[0].sase_block.text: a present block needs non-empty text". Reproduced with `sase bob scan --dry-run` on athena and apollo. Intake uses the same client.requests() call (intake.py:430), so by reading the code (not run live) one `%sase:apollo` task with no recipe should stop new intake on BOTH machines until it is edited. This is the main %o:a, p, Return path. tests/test_models.py:462 pins the wrong rule. Fix: accept empty text when machine.source is block, and treat the recipe as absent.

## Dependencies

- **Blocks:** [bob-cli-122.10](bob-cli-122.10.md) ◐ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.7](bob-cli-122.7.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.8.md) | [bob-cli-122.8](bob-cli-122.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.7][1] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.9][2] | Check follow-ups already recorded by sibling phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md

<!-- sase:referenced-by:end -->
