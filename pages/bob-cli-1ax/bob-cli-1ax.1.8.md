# Bead: bob-cli-1ax.1.8 — Unblocked and frees marks in bob walks

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.8` · **Size:** medium
**Created:** 2026-12-29 23:10:17 EST · **Closed:** 2026-12-30 10:49:35 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

planning_marks: compute both marks from the walks snapshot and verify them against the plugin.

## Notes

[2026-12-30T12:47:04Z · bob-cli-1ax.1.8--1] PROPOSED FOLLOW-UP: Keep-moving mark (⏭) in the capture panel needs a batched successor planner — measured on Apollo, 2026-12-30, installed bob 6a5b0d2, static copy of the real vault (9,946 notes): a dry-run close that runs plan_successors once (`bob capture --dry-run "!note:id"`, 5 tasks x 4 runs) took p50 1479 ms / p95 2752 ms, against p50 62 / p95 174 ms for a plain dry-run capture, on a busy host. So about 1.4 s per close, an upper bound that includes the vault scan and the close itself, not only the planner. Running it for each link is out of the question; the mark needs one shared scan and one planner pass over all links of the day, most naturally beside link_marks in `bob walks`. ⏭ stays deferred as the epic decided.

[2026-12-30T15:47:18Z · bob-cli-1ax.1.8] PROPOSED FOLLOW-UP: bob-plugins test "a pane that opens before the vault write takes the edit itself" (scripts/test-task-status-cycler-today-links.cjs) depends on test order and flakes — run alone with --test-name-pattern it fails every time, also on clean master 61e1fd2a; the whole file passes 24/24 (3 of 3 runs here); one of two full test:unit runs on Apollo failed it. bob-cli-19n.1.11 saw the same flake.

[2026-12-30T15:47:26Z · bob-cli-1ax.1.8] Unrelated bob-plugins failures seen while verifying; this phase changes no plugin source, only a test and a fixture. (1) "the fallback fixture matches bob-cli output for the three-reserved config" fails on the #agent description, tracked by bob-cli-18x. (2) Perf budgets over on a busy Apollo (load 13): api.taskLinks typed keystrokes p95 14-22 ms against 12 ms (see bob-cli-z7), and "synthetic editor updates fit CPU budgets". (3) "ANSWERED pills cost one text check per document version" failed 1 of 2 runs.

[2026-12-30T15:47:51Z · bob-cli-1ax.1.8] VERIFIED: bob walks -f json sends optional link_marks (🔓 unblocked, 🔑 frees) for plain Task Links in today's ledger; walks is unchanged. sase tool run check exit 0 (run d1722406ac49, on 3e40f4ec4), incl. 32 shared walks_cases and a test that ledger_line/path/block_id equal the agenda rows. bob-plugins parity 8/8: the plugin's own 🔓 and 🔑 models give the same links, texts and tooltips. docs-check passes. On the real vault today no link qualifies, so link_marks is absent and the rest of the report equals the installed bob. Timing in docs/develop/capture-performance.md: p95 +5% with 30 marked links on a copy of the real vault, inside the 20% gate; Mac and Athena not measured. ⏭ stays deferred; its measured cost is in note 1.

[2026-12-30T15:49:35Z · bob-cli-1ax.1.8] Closed by explicit `sase stitch create -B close` after create_commit landed da0cc5ce4 ("feat(walks): send unblocked and frees marks for today's Task Links"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-1ax.1.8` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-1ax.1.5](bob-cli-1ax.1.5.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.9](bob-cli-1ax.1.9.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ax.1.8/README.md) | [bob-cli-1ax.1.8](bob-cli-1ax.1.8.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`da0cc5c`](https://github.com/bobs-org/bob-cli/commit/da0cc5ce4761e120dc237a6f1caaaed215437857) | feat(walks): send unblocked and frees marks for today's Task Links | [bob-cli-1ax.1.8](bob-cli-1ax.1.8.md) | 2026-12-30 10:48:55 EST |
| bob-plugins | [`bob-plugins@4386d10`](https://github.com/bobs-org/bob-plugins/commit/4386d105fefe6efd1d12b4c2ccc8d4108af66ca5) | test(ledger-tools): hold unblocked and frees marks to bob's walks vectors | [bob-cli-1ax.1.8](bob-cli-1ax.1.8.md) | 2026-12-30 10:49:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ax.1.8][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ax.1.8/README.md

<!-- sase:referenced-by:end -->
