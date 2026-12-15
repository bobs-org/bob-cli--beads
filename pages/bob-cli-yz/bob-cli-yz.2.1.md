# Bead: bob-cli-yz.2.1 — Grammar 50 — the %o:\<tag\> directive and its retirements (child epic of bob-cli-yz.2)

[Bead Pages](../README.md) / [bob-cli-yz.2](bob-cli-yz.2.md) / bob-cli-yz.2.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-yz.2.md) · **Assignee:** `bob-cli-yz.2.1.land`
**Created:** 2026-12-15 11:05:37 EST · **Closed:** 2026-12-15 15:52:48 EST
**Plan:** [202612/percent\_o\_grammar\_50.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_grammar_50.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/percent_o_grammar_50.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_grammar_50.md

<!-- sase:links:end -->

## Description

Land phase tag-directive-grammar of epic bob-cli-yz as four single-agent phases — a zero-behavior catalog plumbing refactor, one atomic feat(capture)! grammar-50 break, coverage plus the mixed-order guard, and guide docs plus the authorized decision record — so phases tag-catalog-config and tag-menu can start from a shipped grammar 50.

## Notes

[2026-12-15T20:52:27Z · bob-cli-yz.2.1.land] TRIAGED FOLLOW-UPS (bob-cli-yz.2.1 land agent; already dispositioned, do not re-triage): child-phase PROPOSED FOLLOW-UPs of bob-cli-yz.2.1.1-.4 —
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

[2026-12-15T20:52:48Z · bob-cli-yz.2.1.land] Land verified on bob-cli master c58ec2e33. All four phases closed with their commits on master: 4f3a34d05 refactor(capture) TaskTagCatalog plumbing (yz.2.1.1), 485f2589f feat(capture)! grammar 50 (yz.2.1.2), ab27442d4 feat(capture) misplaced_task_tag guard + edge coverage (yz.2.1.3), c58ec2e33 docs(capture) + decision record (yz.2.1.4). Read the source: TaskTagCatalog (six-tag builtin, case-insensitive lookup, near_names over bounded_levenshtein, Bob-owned blocklist, name rule) in task_tags.rs; one resolver in task_tag_policy.rs; config-free %o family classifier in directive.rs; typed-order splice; task_tags_in_group_order, OffClock/AgentRequest spans, off_clock_conflict, and the old %o/%a rows are gone. Probes on the built binary: capture-parse 'x %o:agent' -> grammar 50 with task_tag_sigil + task_tag (hue violet, tag #agent); 'Fix it %o' -> needs [task_tag] + Info incomplete_task_tag rewriting to %o:off; dry run refuses incomplete_task_tag naming %o:off; %a -> retired_agent_marker; %o:off %o:on -> tag_conflict; %o:agnet -> tag_not_configured near %o:agent; %o:ref -> tag_bob_owned; %hide teaches %o:hide; 'Review %o:agent #off' -> misplaced_task_tag moving the directive last; %o:hide %o:OFF writes '#hide #off' byte-identical to hand-typed trailing tags; Stage-1 menu shows one Tag row (%o:, kind task_tag). Decisions honored: capture-percent-o-tags-tasks added, capture-percent-o-writes-off marked superseded-in-part (sase memory read shows it); no Cargo.toml/CHANGELOG edits; only 485f2589f carries '!'. just check exit 0 twice (16008 passed, 0 failed; the second run includes the lander fix); just docs-check exit 0. Integration: the only non-epic commits since the epic started (5b33adc46 ref snapshot PDFs, 36c7ed81c album snapshots, 93f8d2b09 req row keys) touch no capture code or %o/%a docs; bob-plugins consumes none of the retired span kinds; the Mac's grammar-50 work is bob-cli-yz.7. Lander fix (epic-caused, from yz.2.1.3 follow-up #3): clock tag_conflict copy now names the typed deprecated off spelling ('Fix #untracked it %o:on' says '#untracked', not '#off') on capture-parse and strict, with a unit assertion. Follow-up outcomes: z2/z3/z4/z5/z6 created, +1 on bob-cli-s2 and bob-cli-cv, guidance noted on bob-cli-yz.3, flake and leading-edge guard declined with reasons (see the TRIAGED FOLLOW-UPS note). Epic-symbols: none for bob-cli-yz.2.1 or bob-cli-yz.2.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md) | [bob-cli-yz.2.1](bob-cli-yz.2.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a3bef54`](https://github.com/bobs-org/bob-cli/commit/a3bef545ddf50bfd07f14d2bf203ab97950fc049) | fix(capture): name the typed off spelling in %o:on clock conflicts | [bob-cli-yz.2.1](bob-cli-yz.2.1.md) | 2026-12-15 15:54:41 EST |
| bob-cli--plans | [`bob-cli--plans@211f71e`](https://github.com/bobs-org/bob-cli--plans/commit/211f71e32e7657dbd5f2f5ebff97240d8eb35f7d) | chore(plans): mark percent\_o\_grammar\_50 done after bob-cli-yz.2.1 landed | [bob-cli-yz.2.1](bob-cli-yz.2.1.md) | 2026-12-15 15:55:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.2.1.1][1] | Need epic DECISIONS and context | 1 |
| read-by | [agent:bob-cli-yz.2.1.land][2] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md

<!-- sase:referenced-by:end -->
