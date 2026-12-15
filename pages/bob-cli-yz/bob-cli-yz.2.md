# Bead: bob-cli-yz.2 — Grammar 50 — the %o:\<tag\> directive and its retirements

[Bead Pages](../README.md) / [bob-cli-yz](README.md) / bob-cli-yz.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6u.plan.md) · **Assignee:** `bob-cli-yz.2` · **Size:** large
**Created:** 2026-12-15 09:46:47 EST · **Closed:** 2026-12-15 15:52:48 EST
**Plan:** [202612/percent\_o\_tag\_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)

## Description

tag-directive-grammar: feat(capture)! grammar 50. Add the %o: lexer family, a TaskTagCatalog with the built-in default plumbed through every surface, a resolver shared by capture-parse, dry run, and commit, retirement rewrites, multi-tag lines in typed order, task_tag_sigil/task_tag spans with hue, a Stage-1 Tag row, docs, tests, and a bench.

## Notes

[2026-12-15T20:51:24Z · bob-cli-yz.2.1.land] PROPOSED FOLLOW-UP: tag existing tasks from capture (`@route:id %o:agent`) — v1 %o:<tag> is new-task only; this needs its own decision record and the guarded task-edit path (epic plan follow-up 1, carried by the bob-cli-yz.2.1 land agent)

[2026-12-15T20:51:35Z · bob-cli-yz.2.1.land] PROPOSED FOLLOW-UP: `slot: lead` for identity tags (`gtd`/`pre`/`post` and stage tags) so checklist glyphs render — v1 writes every tag after the title; docs/capture.md Tags section notes the caveat (epic plan follow-up 2)

[2026-12-15T20:51:42Z · bob-cli-yz.2.1.land] PROPOSED FOLLOW-UP: per-tag `color:` in capture.tags config, and an Obsidian mark for `#agent` (epic plan follow-up 3)

[2026-12-15T20:51:48Z · bob-cli-yz.2.1.land] PROPOSED FOLLOW-UP: an Obsidian "toggle tag" picker and/or a read-only `bob tags list -f json` that shares the task-tag catalog vocabulary (epic plan follow-up 4)

[2026-12-15T20:51:54Z · bob-cli-yz.2.1.land] PROPOSED FOLLOW-UP: recent unconfigured tags below the catalog in the TAGS menu, only if the closed menu feels limiting (epic plan follow-up 5)

[2026-12-15T20:52:00Z · bob-cli-yz.2.1.land] PROPOSED FOLLOW-UP: if the delegation settle rule ships, key it on capture provenance, never on the retired `%a` token (epic plan follow-up 6)

[2026-12-15T20:52:05Z · bob-cli-yz.2.1.land] PROPOSED FOLLOW-UP: drop the bare-`%o` transition rewrite (`incomplete_task_tag` Info diagnostic rewriting to `%o:off`) after a few release trains — grammar 50 shipped it in 485f2589f (epic plan follow-up 7)

[2026-12-15T20:52:21Z · bob-cli-yz.2.1.land] TRIAGED FOLLOW-UPS (bob-cli-yz.2.1 land agent; already dispositioned, do not re-triage): child-phase PROPOSED FOLLOW-UPs of bob-cli-yz.2.1.1-.4 —
(1) yz.2.1.1#1 six TaskTagCatalog::builtin() construction lines for the capture.tags loader + capture_related/draft.rs task_tags None -> noted on active phase bob-cli-yz.3 (guidance, file:line list on master c58ec2e33).
(2) yz.2.1.1#2 noop_method_call warning records/render.rs:3583 -> new task bob-cli-z5 (xsmall bug).
(3) yz.2.1.2#1 + yz.2.1.3#2 + yz.2.1.4#2 strict malformed/duplicate refusals carry no code, same-line duplicate copy says 'only one line' (generic to every directive: %s:3, %sx, %p1 %p2 reproduce) -> one new task bob-cli-z2 (small bug).
(4) yz.2.1.2#2 possible flake log_history::tests::log_scanner_returns_catalog_without_persisting_during_completion -> declined: not reproduced in 25 isolated runs nor in three later full just check runs (yz.2.1.3 x2, this lander x2).
(5) yz.2.1.2#3 json-outputs.md at its word cap (5999/6000) -> +1 on existing task bob-cli-s2 (duplicate).
(6) yz.2.1.3#1 capture-parse lacks the existing-task shape refusal for %o:<tag> on pomodoro_link/sub_bullet/pomodoro_close (pre-existing since grammar 49) -> new task bob-cli-z3 (medium bug).
(7) yz.2.1.3#3 clock tag_conflict copy named #off when the line typed a deprecated spelling -> caused by this epic; FIXED by the lander in task_tag_policy::clock_conflict_error (now names the typed spelling, e.g. #untracked) with a unit assertion.
(8) yz.2.1.3#4 leading-edge arm for the misplaced_task_tag guard -> declined: the proposer conditioned it on real-world need ('add if it shows up in practice'); no evidence yet.
(9) yz.2.1.3#5 template-row diagnostic range spans the whole quoted field -> new task bob-cli-z4 (small bug).
(10) yz.2.1.3#9 SASE commit-finalizer failure (unreadable_bead_status) discarded tracked edits -> +1 on bob-cli-cv (same remediation; reopened as ready).
(11) yz.2.1.4#1 teach %offclock/%off-clock/%untracked with the %o:off rewrite -> new task bob-cli-z6 (small feature; beyond the approved token table, grammar 49 had no rewrite either).

[2026-12-15T20:53:19Z · bob-cli-yz.2.1.land] Phase verified complete by the bob-cli-yz.2.1 land agent (the phase auto-closed as 'delegated work landed' when child epic bob-cli-yz.2.1 closed). Every tag-directive-grammar step in plan:202612/percent_o_tag_family.md landed on master c58ec2e33: 1 catalog plumbing (4f3a34d05); 2 lexer, 3 resolver, 4 typed-order splice, 5 wire (GRAMMAR_REVISION 50, task_tag_sigil/task_tag spans with hue/tag, need task_tag, new codes; per child ruling 4 no intents field because no JSON surface exposes intents), 6 one Stage-1 Tag row, 10 bench (485f2589f); 7 misplaced_task_tag guard (trailing edge) and 9 edge coverage (ab27442d4); 8 docs plus the decision record and superseded-in-part mark (c58ec2e33; records.md and task-status-hooks.md had no %a/bare-%o mention); 11 follow-ups noted above. just check (16008 passed, 0 failed) and just docs-check pass. No --epic-symbol entries for bob-cli-yz.2. Closing this phase unblocks bob-cli-yz.3 and bob-cli-yz.4; epic bob-cli-yz stays open for its own land agent.

## Dependencies

- **Depends on:** [bob-cli-yz.1](bob-cli-yz.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.3](bob-cli-yz.3.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.4](bob-cli-yz.4.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-yz.2.md) | [bob-cli-yz.2](bob-cli-yz.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.1][1] | Check whether phase 2 concurrently started; avoid conflicts | 1 |
| read-by | [agent:bob-cli-yz.2.1.land][2] | Need the parent phase scope and notes for landing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md

<!-- sase:referenced-by:end -->
