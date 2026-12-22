# Bead: bob-cli-122.11 — Check the whole flow on both machines

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.11

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.11` · **Size:** small
**Created:** 2026-12-21 16:10:21 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

acceptance: run the capture, re-address, swarm, gate, and sync-failure drills with Bryan. It only verifies live behavior, so it ends without a commit.

## Notes

[2026-12-22T11:33:51Z · bob-cli-122.11] PROPOSED FOLLOW-UP: Telegram delivery for gates raised on apollo — today they can be answered only in the Agent Card or in sase tui on apollo; needs work in sase and sase-telegram.

[2026-12-22T11:34:00Z · bob-cli-122.11] PROPOSED FOLLOW-UP: a per-note default machine (for example, every task in one project note defaults to apollo) — decide once addressing single tasks has had some use.

[2026-12-22T11:34:07Z · bob-cli-122.11] PROPOSED FOLLOW-UP: an agent claim that races a Mac edit can drop that edit from the note — vault-sync keeps the remote file whole when one hunk conflicts, and the generated task-count line ("⚪ 0 open · 🔵 16 next/wip …") changes on both sides whenever a claim and a status change overlap. Live case 2026-12-21 22:27 EST in bob.md: the claim of ^agent-walk on apollo (653693d36) beat Bryan closing ^change-ref-panel-keymap and ^fix-notes-capture on the Mac; both closes survive only in _conflicts/bob.kellys-macbook-pro-local-2026-12-21T222741-0500.md, and both tasks were still [/] on 2026-12-22 06:30 EST. body.md had the same kind of conflict at 21:21 with an athena claim, with nothing lost. Idea: resolve that generated line by recomputing it, so the other hunks merge. The policy is documented in docs/vault-git-sync.md#conflict-policy and predates this epic; two claiming machines make it more likely.

[2026-12-22T11:34:14Z · bob-cli-122.11] PROPOSED FOLLOW-UP: sase-bob names the wrong machine when it refuses %dispatch — a plain task whose recipe says %dispatch:apollo is told "write %sase:athena instead", because _dispatch_directive_refusal in src/bob_sase/sase_block.py uses the request owner and not the machine in the directive. Seen with sase bob scan --dry-run on athena at 7675f6b. Smaller wording issue in the same report: a foreign row reads "belongs to apollo · add #agent to run there" even when the task already has #agent.

[2026-12-22T11:42:19Z · bob-cli-122.11] PREP DONE, live drills pending Bryan. Hosts: bob 0.10.0+157.g70f7281 on athena, apollo and the Mac; sase-bob 7675f6b on athena and apollo; doctor 0 errors 0 warnings on both, intake on, no trips. Mac Capture 64eb0e1 (contains a78a96f8) and the 122.9 plugins are installed on the Mac. Dry run in a throwaway vault on both hosts matches the ownership table: a machine-only @apollo task and an @apollo #research_swarm task would launch on apollo and are foreign to athena; a plain task is the reverse; @apolo is refused by athena only, listing athena and apollo; a bare "apollo #plan" recipe is refused and "apollo disk is full" runs. Already seen live: body-7 (122.8) and bob-cli-12d, which Bryan addressed to apollo himself and which runs there with dispatch_host apollo; its epic gate was answered in the TUI, so the Agent Card drill is still open. Memory (record_decisions): machine-owns-agent-request already existed from 122.2; this phase marked capture-edits-sase-blocks superseded in part, added the Agent Machine glossary term, dropped %dispatch from the SASE Block term, and regenerated AGENTS.md and the two docs pages. bob-docs check passes.
DRILLS, all in body.md: untyped-id tasks A (menu p) and B (menu Return Return); ^acc-move (athena, then apollo); ^acc-swarm; ^acc-ask (answer in the Agent Card); a hand-typed sase @apolo task. SYNC DRILL, only if Bryan allows it: watch ~/bob/body.md on apollo for ^acc-sync with #agent, stop bob-vault-sync.service, wait for the claim in the apollo ledger, always start the service again (trap, 15 min cap), then check one bead, one worker, one return.

## Dependencies

- **Depends on:** [bob-cli-122.10](bob-cli-122.10.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.9](bob-cli-122.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.11/README.md) | [bob-cli-122.11](bob-cli-122.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c633921`](https://github.com/bobs-org/bob-cli/commit/c6339215dc832482b0ffa163c7ce27a6b3c615c8) | docs(memory): define Agent Machine and retire part of the SASE capture record | [bob-cli-122.11](bob-cli-122.11.md) | 2026-12-22 06:43:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.7][1] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md

<!-- sase:referenced-by:end -->
