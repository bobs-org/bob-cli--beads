# Bead: bob-cli-122.8 — Prove one task runs on apollo

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.8` · **Size:** small
**Created:** 2026-12-21 16:10:20 EST · **Closed:** 2026-12-21 22:11:34 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

smoke: apply the config in order and follow a hand-typed apollo task from tag to return. It only deploys and observes, so it ends without a commit.

## Notes

[2026-12-22T02:12:22Z · bob-cli-122.8] Deploy done, live test pending Bryan. Applied chezmoi 4204f090 in order: athena (already applied 21:05 EST when I looked), Mac, apollo. Apollo needed `sase scheduler restart`: a running bob_dispatch routine does not pick up a newly enabled job (it kept jobs=[] for over a minute after the apply). First apollo intake run recorded its baseline at 2026-12-22T02:09:31Z with 0 tags, outcome no_op/quiet, no errors. Then `sase bob dispatch handoff --apply` switched apollo from gate to approved (status ok). Run it with SASE_FEATURE_FLAGS unset: agents inherit a flag snapshot that still said approved_launch=false. Doctor: 0 errors, 0 warnings on both hosts. Baseline before the live test: athena ledger 26 requests (newest bob-cli-129), apollo ledger 0. Dry run in a throwaway vault, on both hosts, for body, cash, job and love: a fence naming apollo WITH recipe text would launch on apollo and is skipped by athena; a plain task is the reverse. athena to apollo fleet link: hello failed, credential_expired.

[2026-12-22T02:12:29Z · bob-cli-122.8] PROPOSED FOLLOW-UP: sase-bob rejects a fence that names a machine but has no recipe, and one such task fails the whole requests read. bob reports it as state=present, text="" (documented in bob-cli docs/agents.md and sase_blocks.rs), but sase-bob f7aca8a src/bob_sase/models.py:841 requires non-empty text, so RequestsReport raises "requests[0].sase_block.text: a present block needs non-empty text". Reproduced with `sase bob scan --dry-run` on athena and apollo. Intake uses the same client.requests() call (intake.py:430), so by reading the code (not run live) one `%sase:apollo` task with no recipe should stop new intake on BOTH machines until it is edited. This is the main %o:a, p, Return path. tests/test_models.py:462 pins the wrong rule. Fix: accept empty text when machine.source is block, and treat the recipe as absent.

[2026-12-22T02:41:47Z · bob-cli-122.8--1] Live test started and the empty-recipe bug is fixed. Bryan pasted two tasks into body.md at 21:16 EST; each host took only its own. apollo: sase @apollo task claimed 21:18 as body-7, launched on the 21:32 tick without a gate (dispatch_host apollo). athena: plain task claimed 21:20 as body-8 (dispatch_host athena), launched about 21:39. Both then sat QUEUED on 'insufficient capacity' on their hosts. Bug from note 2 fixed with Bryan's OK in sase-bob 5d5b64e: empty text with machine.source=block now reads as no recipe; empty text without a machine still fails closed. Fast-forwarded f7aca8a -> 5d5b64e on athena and apollo under the dispatch lock; the next tick on each says outcome=ok, doctor 0 errors 0 warnings. sase bob scan --dry-run in a throwaway vault, installed version, both hosts: machine-only fence 'would launch' on apollo and 'belongs to apollo' on athena; the old version aborted. STILL OPEN: body-7 and body-8 have not run yet, so tag-to-return is not proven.

[2026-12-22T02:42:05Z · bob-cli-122.8--1] PROPOSED FOLLOW-UP: sase-bob CI on main is red before 5d5b64e — 24 failures at f7aca8a and failing runs back to at least 2026-12-21 22:52Z, mostly research-mode harvest and redo tests in tests/test_harvest.py, test_reactions.py and test_draft.py, plus test_mirror_tooling.py::test_v11_adds_mirror_digest_defaulting_to_null and test_handoff.py::test_apply_switch_is_idempotent_and_replays_launch_and_drop_refuse. The local failures I saw are identical with and without my change, so a real regression in sase-bob can now land unnoticed.

[2026-12-22T03:11:34Z · bob-cli-122.8--2] Both live tasks went from tag to return on the right machine. body-7 (sase @apollo fence): one request in apollo's ledger, one bead, one worker (run 20261221212731 on apollo, ran `hostname`), launched with no gate, returned 'Hostname is apollo', dispatch_host and host both apollo. Athena wrote nothing for it: no row in its ledger, no worker run, and its two body.md commits (c7206b824, 3415b32fa) touch only the plain task. body-8 (plain): one request in athena's ledger, one bead, one worker (run 20261221213934 on athena), returned athena, no row or run on apollo. Dispatch status: apollo outcome=no_op, athena outcome=ok, intake on, no trips. sase bob doctor: 0 errors, 0 warnings on both. Empty-recipe fix is sase-bob 5d5b64e, live on both hosts, checked by dry run only and not with a live machine-only task. Both workers waited 20 to 45 minutes for a runner slot. Bryan chose to skip the athena to apollo link repair, so that link is still expired. Both tasks in body.md are left at review_thin for Bryan.

## Dependencies

- **Blocks:** [bob-cli-122.10](bob-cli-122.10.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.7](bob-cli-122.7.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.8.md) | [bob-cli-122.8](bob-cli-122.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.11][1] | See how smoke asked Bryan to arm tasks and which agents worked it | 2 |
| read-by | [agent:bob-cli-122.7][2] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.8--1][3] | Need the phase scope, notes, and design file to resume after answered questions | 1 |
| read-by | [agent:bob-cli-122.9][4] | Check follow-ups already recorded by sibling phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.8.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md

<!-- sase:referenced-by:end -->
