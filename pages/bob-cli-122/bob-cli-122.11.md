# Bead: bob-cli-122.11 — Check the whole flow on both machines

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.11` · **Size:** small
**Created:** 2026-12-21 16:10:21 EST · **Closed:** 2026-12-22 11:23:29 EST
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

[2026-12-22T15:56:39Z · bob-cli-122.11--1] DRILLS, interim 2026-12-22 10:56 EST (Bryan answered "All captured"; sync drill declined, so it is NOT RUN).
PASS apollo route: ^drill-b-report, fence @apollo, bead body-9, claimed and returned on apollo ("Hostname is apollo"), closed done.
PASS unknown machine: ^drill-unknown got the row "unknown machine apolo · use one of: athena, apollo" from athena (vault ed8573edc); apollo wrote nothing.
PASS, but weaker than planned, move: ^acc-move has one bead, body-a, run and returned on apollo; athena has no request or observation for it. The Mac synced only after the second capture (vault 9f27d38e3 already says @apollo), so athena never saw the task and the live drill did not exercise a move after athena reserved it. That case is covered by sase-bob tests/test_machine_routing.py (test_draft_drops_a_moved_reserved_request and others): 10 passed at 2f87891.
OPEN QUESTION menu: the Mac wrote @athena for Drill A and @apollo for Drill B, the reverse of the written steps (A = p, B = Return Return), in vault 00ad4cf1f. bob capture-complete on apollo is right: athena is the first, default row and "p" leaves only apollo. Swapped by hand or a Mac Capture fault is not established; Bryan said the menus behaved as described.
PENDING: ^drill-report on athena (body-b), ^acc-swarm on apollo (body-c, lead research.body-c.final), ^acc-ask on apollo (body-d, needs an answer in the Agent Card).

[2026-12-22T16:23:01Z · bob-cli-122.11--2] DRILLS, final 2026-12-22 (completes note 6).
PASS athena route: ^drill-report, fence @athena, bead body-b, one request, claimed and run on athena, return "Hostname is athena; nothing was changed." apollo has no request or observation for it.
PASS swarm: ^acc-swarm (#research_swarm, fence @apollo), bead body-c, one request, on apollo only. research.body-c.final closed it done at 11:13 EST; report registered as file:explicit:87ece0ac8dc9d78d5c90ca5e (research:202612/bob_cli_122_agent_machine_routing/bob_cli_122_agent_machine_routing.md); card state review.
PASS Agent Card answer: ^acc-ask, bead body-d, on apollo only. Gate 5b81d829 was answered "Red" with source mobile, and the apollo gateway audit names the paired device "Obsidian (bob-ledger-tools)", platform desktop, so not the TUI. body-d--1 returned "the answer is Red". Seen once: the answering process started 11:08:34 EST and the gate accepted the answer at 11:09:39, about 65 s later.
NOT RUN sync failure: Bryan declined stopping vault sync on apollo, so recovery from a sync failure during a claim has no live check.
WEAK move drill stays as written in note 6: athena never saw the task before it moved.
All five claimed drills have exactly one bead each (body-9 to body-d).

[2026-12-22T16:23:09Z · bob-cli-122.11--2] PROPOSED FOLLOW-UP: Mac Capture machine menu, unexplained swap — Drill A was to be typed with "p" (apollo) and was saved @athena; Drill B with Return twice (athena) and was saved @apollo (vault 00ad4cf1f). Bryan said the menus behaved as described and has not explained the swap. Swapped keys look likelier than a bug, but neither is proven: bob capture-complete is right, and reading Mac Capture at 73bb5e6f found no path that gives this result. Accepting an old menu row after "p" should leave the "p" behind in the draft, and the saved fences have no recipe text. Gap: SaseMachineHostedTests covers Return before the menu arrives, but no test named there covers "p" then Return before the reply to "p". Next step: Bryan retypes one task ending %o:a, then p, and checks that the preview says apollo; add that hosted test.

[2026-12-22T16:23:17Z · bob-cli-122.11--2] PROPOSED FOLLOW-UP: Agent Cards show launched_at five hours early — sase-bob _rfc3339 (src/bob_sase/harvest.py:3216-3226 at 2f87891) labels the 14-digit artifact timestamp as UTC, but it is New York local time. body-b: run 20261222105920 gives launched_at 2026-12-22T10:59:20+00:00 beside ended_at 2026-12-22T16:00:47+00:00, so a run of about a minute reads as five hours. Cards from both hosts are affected. Not from this epic: that code arrived in 1d29316 (2026-12-17).

[2026-12-22T16:23:29Z · bob-cli-122.11--2] Live acceptance on athena and apollo, 2026-12-22. Passed: athena route (body-b), apollo route (body-9), unknown machine refusal, #research_swarm on apollo with its report registered (body-c), question answered from the Obsidian Agent Card (body-d). Weak pass: the move drill (body-a) ran once on apollo, but athena never saw the task first; only sase-bob tests cover that case. Not run: the sync-failure drill, declined by Bryan. Unexplained: Drills A and B were saved with the opposite machines, recorded as a PROPOSED FOLLOW-UP. No epic symbols and no commit.

## Dependencies

- **Depends on:** [bob-cli-122.10](bob-cli-122.10.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.9](bob-cli-122.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md) | [bob-cli-122.11](bob-cli-122.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c633921`](https://github.com/bobs-org/bob-cli/commit/c6339215dc832482b0ffa163c7ce27a6b3c615c8) | docs(memory): define Agent Machine and retire part of the SASE capture record | [bob-cli-122.11](bob-cli-122.11.md) | 2026-12-22 06:43:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.11][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-122.7][2] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md

<!-- sase:referenced-by:end -->
