# Bead: bob-cli-5w — Successor Links: a closed planned task hands its slot to the tasks it unblocks

[Bead Pages](../README.md) / bob-cli-5w

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.0p.linker.w0` · **Assignee:** `bob-cli-5w.land`
**Created:** 2026-10-09 11:54:15 EDT
**Plan:** [202610/successor\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/successor_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/successor_links.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 17 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/successor_links.md

<!-- sase:links:end -->

## Description

When a Bob close gesture completes a task planned in today's ledger, every direct dependent that this close fully unblocked is linked into the predecessor's slot and becomes Next in the same write. Bob close gestures are Obsidian Ctrl+Enter, `bob capture` `!note:id`, and the `=x…` / `=!` Pomodoro closes. The slot is right after the predecessor's Task Link, or the same-name continuation when the whole session closed. One grouped notice says what was linked, where, and why: a card in Obsidian, the live preview plus one notification line in Bob Mac Capture, and rows in the CLI. Capture gets faster, not slower: on apollo, plain and `=x` previews take ≤ 40 ms, and closing a real prerequisite takes ≤ 70 ms.

## Notes

[2026-10-09T19:53:23Z · bob-cli-5w.land] LAND AUDIT: Read the epic and all 11 child scopes/notes plus approved plan:202610/successor_links.md. Reviewed actual source and epic commits (bob-cli 16df9b6/e190a7d/eb6fa0d/08da012/02029a7; plugins aff37aa/a06b403/fa0631f/e8b3584/22e96a3; Mac f4a36e3). Current checked-out heads: bob-cli 4cc1281, plugins 22e96a3, Mac ee19240. DECISIONS honored: no memory edits. All 11 phases and prerequisite tasks 5v/3k closed; no parent link; epic-symbols empty. Fresh cargo build passed and 93/93 focused plugin successor/nav/glyph tests passed. Executable sandbox audit nevertheless found EPIC BLOCKERS: (1) daily-note successor status/ID edits are overwritten by separately staged ledger postimage: with ID JSON claims Next but bytes stay Blocked; without ID capture panics at task_blocks.rs:243 (tracked task headline is not a task). (2) Planned ID-less root with ID-bearing embedded subtask closes both but loses inherited anchor, recovering D to Ready/not_planned_today; JS adapters likewise do not propagate rootKey and normalization strips it. (3) marker-positive invalid UTF-8 prerequisite note is silently omitted: D depending on p,q incorrectly links after p closes and reports checked. (4) Rust inbox filename rule and JS default disagree with nav/root-plus-direct-area-child semantics; root inbox repro reports inbox=false. (5) JS Warm adapter emits ambiguous [[d#^d]] for a/d.md when prose-only b/d.md also exists; Rust catalog counts both. (6) real finalize still full-scans through legacy recovery and retirement; a Warm harness reads unrelated decoy twice, while the guard tests only the isolated new pass. Repairs and true end-to-end coverage are planned as one medium tale, which must finish this landing. INTEGRATION: inventoried every non-epic commit since first epic commit and corresponding linked histories. New reset/restart/swap paths preserve tasks and must never trigger successors; add combined-draft coverage of their ledger moves/net reporting. Ref-task parent/#ref work must remain ordinary-task compatible. Mac start-card build fix ee19240 is already present. Early full-vault 130-162ms phase timings conflict with .11 faster samples; rerun exact current-binary/full-copy acceptance rather than filing unmet epic performance as separate work. Epic remains open.

[2026-10-09T19:53:27Z · bob-cli-5w.land] FOLLOW-UP TRIAGE COMPLETE via /sase_new_task (all child proposals collected, no duplicates created): All phases decision-record proposals consolidated as ready memory task bob-cli-63; all glossary proposals as ready memory task bob-cli-64. They were auto-declined without human review, so memory remains untouched. Nine Pandoc return_links failures proposed by 5w.1 #4, .2 #1, .3 #3, .4 #3, .10 #4, .11 #3 -> +1 on existing bob-cli-5t with phase provenance. Roll-decay clock failures from .6 #3, .7 #1, .8 #4, .9 #3, .10 #3, .11 #4 -> +1 bob-cli-5r. Ranker timing flake from .8 #5/.10 #3 -> +1 bob-cli-3w. Mac comma-assist CI failure .5 #3/.11 #6 -> DISCOVERED ISSUE on causally owning active bob-cli-60, already handled by 60.2; no duplicate task. README version-table staleness .11 #5 -> DISCOVERED ISSUE on active bob-cli-5y, caused by a0a417a/5y.6; coalesce row refresh during plugin repair shipping if still stale. Declined separate tasks for inbox parity (.3 #5), Warm-cache legacy recovery (.8 #3), and capture latency target shortfall (.3 #4/.4 #4): these are explicit original-epic acceptance obligations and stay in its repair plan. Ready statuses and corroborations were confirmed; all proposal outcomes are recorded here for the coder to include in the final close note.

[2026-10-11T20:41:22Z · bob-cli-6l.5.1.land] DISCOVERED ISSUE: On 2026-10-11, successor and unblocked-glyph plugin tests fail because their fixtures are pinned to 2026-10-09 while Live Preview, completion stamps, and today's-note checks call new Date(). Reproduced from bob-plugins master fa7db2f while landing bob-cli-6l.5.1 (proposals from bob-cli-6l.5.1.2, bob-cli-6l.5.1.3, and bob-cli-6l.5.1.4; also noted by closed phase bob-cli-6l.1). node --test on test-ledger-tools-unblocked-glyph.cjs, test-task-status-cycler-successor-polish.cjs, and test-task-status-cycler-successor-wiring.cjs: 68 passed, 16 failed. Glyph Live Preview builds 0 decorations (expected 1) because 271-plugin-unblocked-glyph.js uses new Date() while the fixture TODAY is 2026-10-09. Wiring and polish failures mix that clock drift (completion:: 2026-10-11 vs expected 2026-10-09, and [*] links that are not written because the daily note is no longer today) with the same successor paths this epic still owns. Not caused by the Stats epic. No separate task filed.

[2026-10-13T21:33:43Z · bob-cli-7c.land] INTEGRATION (bob-cli-7c land agent): bob-cli-7c (Successor Offers, landed 2026-10-13) superseded this epic's auto-link contract. docs/task-dependencies.md §12 is now 'Successor offers': SL link expectations mean 'offered; linked when picked'. The breaker (SL17/PP15) and not_planned_today are deleted. Unplanned predecessors offer at the implicit destination or report no_destination. decisions:unblocked-tasks-are-offered records the rule. Any remaining verification for this landing must check against the offer contract, not auto-linking.

[2026-10-14T11:19:52Z · 7k] DISCOVERED ISSUE: Counted task toggle verification on bob-plugins 0833789 (2026-10-14) reproduced the four ledger-tools unblocked-glyph clock failures in npm test and in isolation. Ledger source and tests are unchanged from HEAD; same fixture-date mismatch previously recorded in note 3, now corroborated on bob-cli-6v. Evidence: file:explicit:9d8a34837f6498f5ee81a4e8. Task-status-cycler plus build tests pass 384/384.

[2026-10-19T12:14:36Z · research.4y.cdx] DISCOVERED ISSUE: Independent cdx Today-marker research on unchanged bob-plugins 5ef8cbe4eb29c9a27a72623ec1ca5c7d9f639604 reproduced the four known unblocked-glyph date-fixture failures on 2026-10-19 (85/89 pass across five focused suites). Corroborated bob-cli-6v; no new task. Fixture lines 179 and 188-190 mix wall-clock DAILY with October 9 completion dates. Evidence: file:explicit:0bc928bce76885083a493783.

[2026-10-23T12:08:37Z · bob-cli-aq.land] DISCOVERED ISSUE: bob-cli-aq landing independently reproduced the four known unblocked-glyph failures in npm test on unchanged bob-plugins 060395d (2026-10-23). Proposing beads aq.1/aq.2/aq.3 note 1; corroborated bob-cli-6v (+1), evidence file:explicit:0a34f570c8df4a1a3090c7f9. git history confirms the clock-mixed test fixture was introduced by a06b403 / bob-cli-5w.9. This is the same causally owned failure already recorded in notes 3, 5, and 6, not new Alt+P work.

[2026-11-02T00:00:25Z · bob-cli-fb.2.1.land] DISCOVERED ISSUE: Baseline close-latency evidence proposed by bob-cli-fb.2.1.3 note #1 during keep-moving landing. That worker measured pre-keep-moving base 83e11967 at p50 203/220 ms for a ! dry-run on a 6826-note temporary vault copy on loaded apollo (50 reps), versus the still-owned 70 ms target. This is the same unmet close-path acceptance retained here in landing notes #1/#2 and bob-cli-65 timing evidence, not a new duplicate of fixed eager-discovery task bob-cli-5v. The bob-cli-fb.2.1 land source audit separately confirms keep-moving newly enters SuccessorTypeRouting::load -> Catalog::load -> scan_root_areas on its triggering path; its reported additional 45-55 ms and duplicate catalog scan remain bob-cli-fb.2.1 repair work. These timings are attributed to the proposing worker, not an independent rerun by this lander. Recheck baseline and post-fix distributions under matched load; do not mark the 70 ms target passed from these figures.

[2026-11-02T01:53:26Z · bob-cli-fb.2.1.land--1] DISCOVERED ISSUE: Post-fix keep-moving close latency on apollo (release d712168f + fb.2.1 repairs, 6546-md 2.1G temp copy of ~/bob, isolated BOB_CONFIG_FILE=/definitely/missing, BOB_NOW=2026-10-05 09:30:00, load ~16-20 on 16-core, 50 reps dry-run json). Triggering !perf_badges:t (keep_moving 3, trigger last_planned, group keep_moving) p50 198.7ms min 152.2 p90 245.1 max 469.1 mean 207.8. Silent nontriggering !perf_simple:s (km 0/unblocked 0/still 0) p50 156.2ms min 113.0 p90 175.1 max 246.6 mean 156.7. Hello p50 6.5ms. 70ms target still missed; ~42ms triggering delta remains but absolute floor (~156ms silent) is pre-feature and stays owned here per 5w acceptance. Lazy routing verified by unit counters (ROUTING_LOAD_COUNT 2 for 2 triggering calls, FULL_ROOT_SCAN_COUNT 0). Attributed to bob-cli-fb.2.1.land post-fix measurement, not an independent rerun of 83e11967 base.

[2026-12-02T13:14:40Z · 1iw--1] DISCOVERED ISSUE: ToolRun 8e12681b27a4f0f2242e8c9eafba7f2e on HEAD 3acab485 fails three tests in tests/cli/capture/relations_dependents.rs: closing_a_project_source_moves_its_edge_without_linking_residents (line 1487), idless_dependent_gets_an_id_only_when_the_move_is_accepted (line 1444), and moving_a_project_dependent_does_not_add_edges_to_residents (line 1318). The captured notes still contain the expected task and dependency links, but the assertions reject the resulting move/link state. These move/close dependency edge failures are plausibly within the successor handoff surface tracked by this epic; no behavior changes were made here.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-5w.1](bob-cli-5w.1.md) | Lazy, shared, prefiltered vault snapshot for capture (bob-cli-5v) | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5w.10](bob-cli-5w.10.md) | Reopen takes successors back; Alt+\] closes join the pass | ✓ closed | medium | 2026-10-09 | 1 | 2 |
| [bob-cli-5w.11](bob-cli-5w.11.md) | End-to-end verification and memory | ✓ closed | small | 2026-10-09 | 0 | 0 |
| [bob-cli-5w.2](bob-cli-5w.2.md) | Specify Successor Links once, in docs and vectors | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5w.3](bob-cli-5w.3.md) | Successor planner and \`!note:id\` wiring in bob capture | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5w.4](bob-cli-5w.4.md) | Recovery and successor links inside Pomodoro closes | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5w.5](bob-cli-5w.5.md) | Successor Links in Bob Mac Capture previews and notifications | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5w.6](bob-cli-5w.6.md) | The Unblocked notice card and nav \`api.notice\` | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5w.7](bob-cli-5w.7.md) | Pure successor helpers in task-status-cycler | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5w.8](bob-cli-5w.8.md) | Recover-and-link on every Ctrl+Enter close, with one notice | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5w.9](bob-cli-5w.9.md) | Read-time 🔓 hand-off glyph in today's ledger | ✓ closed | small | 2026-10-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5w: Successor Links: a closed planned task hands its slot to the tasks it unblocks [in_progress]"]
    n1["bob-cli-5w.1: Lazy, shared, prefiltered vault snapshot for capture (bob-cli-5v) [closed]"]
    n2["bob-cli-5w.10: Reopen takes successors back; Alt+] closes join the pass [closed]"]
    n3["bob-cli-5w.11: End-to-end verification and memory [closed]"]
    n4["bob-cli-5w.2: Specify Successor Links once, in docs and vectors [closed]"]
    n5["bob-cli-5w.3: Successor planner and `!note:id` wiring in bob capture [closed]"]
    n6["bob-cli-5w.4: Recovery and successor links inside Pomodoro closes [closed]"]
    n7["bob-cli-5w.5: Successor Links in Bob Mac Capture previews and notifications [closed]"]
    n8["bob-cli-5w.6: The Unblocked notice card and nav `api.notice` [closed]"]
    n9["bob-cli-5w.7: Pure successor helpers in task-status-cycler [closed]"]
    n10["bob-cli-5w.8: Recover-and-link on every Ctrl+Enter close, with one notice [closed]"]
    n11["bob-cli-5w.9: Read-time 🔓 hand-off glyph in today's ledger [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n1 -.-> n5
    n2 -.-> n3
    n4 -.-> n5
    n4 -.-> n8
    n4 -.-> n9
    n4 -.-> n11
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n3
    n8 -.-> n10
    n9 -.-> n10
    n10 -.-> n2
    n11 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-5w.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.1/README.md) | [bob-cli-5w.1](bob-cli-5w.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-5w.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.10/README.md) | [bob-cli-5w.10](bob-cli-5w.10.md) | 2 |
| [bbugyi200.apollo.bob-cli-5w.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.2/README.md) | [bob-cli-5w.2](bob-cli-5w.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-5w.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.3/README.md) | [bob-cli-5w.3](bob-cli-5w.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-5w.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.4/README.md) | [bob-cli-5w.4](bob-cli-5w.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-5w.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.5/README.md) | [bob-cli-5w.5](bob-cli-5w.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-5w.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.6/README.md) | [bob-cli-5w.6](bob-cli-5w.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-5w.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.7/README.md) | [bob-cli-5w.7](bob-cli-5w.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-5w.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.8/README.md) | [bob-cli-5w.8](bob-cli-5w.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-5w.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5w.9/README.md) | [bob-cli-5w.9](bob-cli-5w.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-5w.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-5w.land.md) | [bob-cli-5w](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`16df9b6`](https://github.com/bobs-org/bob-cli/commit/16df9b6a63161023f1acb1a828fe8af4d1cfa886) | feat(deps): add Successor Links contract docs and vectors | [bob-cli-5w.2](bob-cli-5w.2.md) | 2026-10-09 12:21:19 EDT |
| bob-cli | [`e190a7d`](https://github.com/bobs-org/bob-cli/commit/e190a7dc84e74ff2e58abae96405edc0be4727c9) | perf(capture): lazy vault snapshot for capture batches | [bob-cli-5w.1](bob-cli-5w.1.md) | 2026-10-09 12:24:26 EDT |
| bob-plugins | [`bob-plugins@aff37aa`](https://github.com/bobs-org/bob-plugins/commit/aff37aabe48815166905723b9739a495aa4e1bb9) | feat(bob-navigation-hotkeys): add unblocked-notice fragment with api.notice v1 | [bob-cli-5w.6](bob-cli-5w.6.md) | 2026-10-09 12:34:26 EDT |
| bob-plugins | [`bob-plugins@a06b403`](https://github.com/bobs-org/bob-plugins/commit/a06b403d80c0695bce9ed4a44b858916aea8a0b4) | feat(ledger-tools): read-time unblocked hand-off glyph in today's ledger | [bob-cli-5w.9](bob-cli-5w.9.md) | 2026-10-09 12:44:27 EDT |
| bob-plugins | [`bob-plugins@fa0631f`](https://github.com/bobs-org/bob-plugins/commit/fa0631f56e1ab4e690d644ef8dac9ff1fafbd6d0) | feat(task-status-cycler): add pure successor-link helpers and vector tests | [bob-cli-5w.7](bob-cli-5w.7.md) | 2026-10-09 12:49:09 EDT |
| bob-plugins | [`bob-plugins@e8b3584`](https://github.com/bobs-org/bob-plugins/commit/e8b3584bdb1144c82f84a6f0da74d96d9a8de6fb) | feat(task-status-cycler): recover-and-link successors on every Ctrl+Enter close with one notice | [bob-cli-5w.8](bob-cli-5w.8.md) | 2026-10-09 13:18:35 EDT |
| bob-cli | [`eb6fa0d`](https://github.com/bobs-org/bob-cli/commit/eb6fa0d712475f350d44aa757d8b3092b66611c6) | feat(task-complete): add successor planner and wire into !note:id unblocking | [bob-cli-5w.3](bob-cli-5w.3.md) | 2026-10-09 13:32:35 EDT |
| bob-cli | [`08da012`](https://github.com/bobs-org/bob-cli/commit/08da0125d9fca0d6f05f5598b35deed1a57de62e) | docs(hooks): option-bracket closes join the successor pass; same-day reopen takes links back | [bob-cli-5w.10](bob-cli-5w.10.md) | 2026-10-09 13:39:01 EDT |
| bob-plugins | [`bob-plugins@22e96a3`](https://github.com/bobs-org/bob-plugins/commit/22e96a32bae18560e259a734f2ebb3150ca78003) | feat(task-status-cycler): same-day reopen takes back successors; Alt+\]/Alt+\[ closes join the pass | [bob-cli-5w.10](bob-cli-5w.10.md) | 2026-10-09 13:43:52 EDT |
| bob-cli | [`02029a7`](https://github.com/bobs-org/bob-cli/commit/02029a736a2cbc693bb9e7de3445a19562c06019) | feat(capture): run recovery and successor linking inside Pomodoro closes | [bob-cli-5w.4](bob-cli-5w.4.md) | 2026-10-09 14:25:54 EDT |
| bob-mac-capture | [`bob-mac-capture@f4a36e3`](https://github.com/bobs-org/bob-mac-capture/commit/f4a36e3900f060c6eef2b7c97bdc8522ba6cf4da) | feat(capture): preview and announce successor links | [bob-cli-5w.5](bob-cli-5w.5.md) | 2026-10-09 14:46:23 EDT |
| bob-cli | [`9b44dc6`](https://github.com/bobs-org/bob-cli/commit/9b44dc66b5887fef656969657335b85e7ff5549c) | fix(successors): repair landing blockers across capture engines | [bob-cli-5w](README.md) | 2026-10-09 17:00:10 EDT |
| bob-plugins | [`bob-plugins@fa3d427`](https://github.com/bobs-org/bob-plugins/commit/fa3d427de52822c71508e37ac95bbae2e9b1e82a) | fix(task-status-cycler): single-pass finalize with rootKey anchors and parity | [bob-cli-5w](README.md) | 2026-10-09 17:00:48 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:7k][1] | Check successor epic ownership of the reproduced unblocked-glyph clock failures | 1 |
| read-by | [agent:bob-cli-5w.1][2] | epic context for phase | 1 |
| read-by | [agent:bob-cli-5w.10][3] | epic scope for phase 5w.10 | 1 |
| read-by | [agent:bob-cli-5w.2][4] | epic context for phase | 1 |
| read-by | [agent:bob-cli-5w.5][5] | Need epic decisions and design | 1 |
| read-by | [agent:bob-cli-5w.6][6] | Need epic scope and decisions | 1 |
| read-by | [agent:bob-cli-5w.7][7] | epic context for phase | 1 |
| read-by | [agent:bob-cli-5w.8][8] | epic context | 1 |
| read-by | [agent:bob-cli-5w.9][9] | epic context for phase | 1 |
| read-by | [agent:bob-cli-6l.5.1.2][10] | Need the active successor epic context for clean-base test failures | 1 |
| read-by | [agent:bob-cli-6l.5.1.land][11] | Confirm the discovered-issue note text was stored | 3 |
| read-by | [agent:bob-cli-7c.land][12] | Check whether the in-progress Successor Links epic conflicts with or is superseded by bob-cli-7c | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][13] | Check for open phases colliding with batch-14 candidates | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][14] | Check plan ownership overlap with batch-12 candidates | 2 |
| read-by | [agent:bob-cli-fb.2.1.land--1][15] | Need 5w scope for perf floor attribution | 2 |
| read-by | [agent:research.37.mus][16] | research ^^ picker needs successor prompt inspiration | 1 |
| read-by | [agent:research.4y.cdx][17] | Check the active successor-link epic owning the unblocked glyph tests for causal follow-up routing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.7k/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.10/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.5/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.6/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.7/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.8/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.9/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.5.1.2/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.5.1.land/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7c.land/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fb.2.1.land.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.37.mus/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4y.cdx/README.md

<!-- sase:referenced-by:end -->
