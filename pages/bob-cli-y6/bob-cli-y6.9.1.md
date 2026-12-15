# Bead: bob-cli-y6.9.1 — Rust writers stamp witnessed births

[Bead Pages](../README.md) / [bob-cli-y6.9](bob-cli-y6.9.md) / bob-cli-y6.9.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.9.md) · **Assignee:** `bob-cli-y6.9.1.land`
**Created:** 2026-12-15 00:50:20 EST · **Closed:** 2026-12-15 06:53:31 EST
**Plan:** [202612/rust\_birth\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_birth_writers.md)

## Previously Closed

> ↺ Closed 2026-12-15T09:53:16Z · done
>
> (none)
>
> Reopened 2026-12-15T10:09:01Z by an epic work preclaim

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/rust_birth_writers.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_birth_writers.md

<!-- sase:links:end -->

## Description

Every gesture-born Rust task birth writes `[created_at:: YYYY-MM-DDTHH:MM]` from the gesture's one clock (capture, project-note capture, Task Split and req carry, `bob ref create` reading tasks, book births), Google Keep imports write Keep's own instant, and every reconstruction, recurring line, and ambiguous writer stays date-only, with capture lanes inside their latency budgets.

## Notes

[2026-12-15T09:53:16Z · bob-cli-y6.9.1.land] Land verified. Step 1: read all three phases (y6.9.1.1 capture-births b779151f, y6.9.1.2 split-keep-births 7751698e, y6.9.1.3 ref-book-births 840f9e6a) and their notes, and reviewed the source against plan:202612/rust_birth_writers.md and its governing decisions. task_instants::stamp_birth is the one placement path (None/refusal/authored created_at unchanged, trailing newline kept); format_task_line/format_pomodoro_task_line/format_task_line_with_status take Option birth; capture Task/^id/:/%z/%f births and the queued ref fallback pass the draft now; gmail passes None; Keep derives (created, minute) from Keep's one instant in Bob's zone (unparseable -> None); project-note residents stamp only when Bob appends created; plan_task_split/carry_req stamp from one clock per gesture (Close Card threads the capture draft clock, no second sample); SyncOptions/PdfSyncPlan.birth_minute is Some only on the synchronous bob ref create pipeline, Insert stamps only ReadingTaskKind::Birth, book birth stamps ^prj owner + chapter 1, overwrite accepts/carries one valid chapter-1 minute and still protects others, promotion/annotations/migration/scans/drains/reopens stay date-only. No closed_at written, no Cargo.toml/CHANGELOG edits; feat(capture)! marks the documented output break. Bench (y6.9.1.1, 15 runs, base 8e9839b5): worst lane dry-run-plain 11.1->11.9 ms p50 (+6.8%), all lanes in budget. Smoke test on a scratch vault with BOB_NOW=2026-12-14 19:15:42 TZ=America/New_York: plain capture -> [created_at:: 2026-12-14T19:15] [created::2026-12-14]; %f -> [fresh:: ] [created_at:: ] [created::]; typed [repeat:: every day] date-only; & capture puts the companion left of [created::] [id::] [dependsOn::]; bob task split stamps the new task; bob task tidy reports 0 repairs. Step 2 integration: commits since the epic started are 623e6bc5 (agents requests, read-only), f79b2674 (bob agents bind), and three docs-only task-instants Rollout bullets for plugin writers. bind consumes #agent and lands its link left of the companion; added bind_tests a_capture_born_minute_stays_beside_created_after_bind and confirmed end to end (requests title clean, bound line resolves, tidy clean). Epic-caused doc drift fixed: docs/reference/capture-syntax.md Output/markdown byte examples, docs/index.md inline line, docs/guides/add-prerequisites.md, docs/start/first-bob-day.md now show the companion (09:02 = docs sandbox DEFAULT_NOW and capture.svg); bob-task card fences left alone (the docs renderer has no minute folding and they depict cards, not bytes); clarified task-instants.md Rollout 'a Keep import' -> 'a Keep link's reading task'. Removed the duplicated #[test] on capture_project_note.rs managed_log_shaped_bullets_are_not_special_cased (pre-existing since 8e9839b5, reported by y6.9.1.1 #3 and y6.9.1.3 #3). Gates: just check exit 0 (15875 passed, 0 failed), just docs-check passed. Follow-up triage: y6.9.1.1 #2 bench_capture A/B noise -> new task bob-cli-yf (bug, small; sequential per-binary sampling, related to bob-cli-ww/ug, not a duplicate); y6.9.1.1 #3 and y6.9.1.3 #3 duplicate #[test] -> fixed here; y6.9.1.3 #3 doc gap -> fixed here (epic-caused); y6.9.1.2 #1 bob-plugins task_split vectors copy lacks SP70-SP74/input.now (verified at bob-plugins be303867) -> DISCOVERED ISSUE note on bob-cli-y6 (causal to the parent epic, whose y6.11 phase owns the JS copy); y6.9.1.3 #2 capture ref-job/Keep-link reading-task minute -> DISCOVERED ISSUE note on bob-cli-y6 (witness-rule classification call for Bryan; currently date-only and documented). Declined: a docs bob-task fence minute renderer (cards are not byte claims). epic-symbols: none.

[2026-12-15T10:09:01Z · bob-cli-y6.9.1.land] STITCH FAILED: host finalization failed (stitch_failed) for run 20261215005213 (bob-cli-y6.9.1.land); reopening this run's still-current done closes.
Repositories without landing proof: plans (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12/sase/repos/plans; no landing marker).
Repositories landed or discharged: main (commit 749f0383383c).
Preserved commit-message paths: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12/.sase/finalizers/commit-message-4004030-1797328490593168253.txt; /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12/sase/repos/plans/.sase/finalizers/commit-message-4004030-1797329324576871533.txt.
Failure evidence: Commit finalizer failed: dirty work vanished without an attributable commit. The finalizer will not treat discarded, reset, or foreign-agent work as successful finalization.
- plans: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12/sase/repos/plans (HEAD did not advance)
  - HEAD: 5c8d3c4eb25003a3e4e2cf22b4620d7ef04e2dd3 -> 5c8d3c4eb25003a3e4e2cf22b4620d7ef04e2dd3
  - next step: HEAD did not advance and no run-owned commit marker was recorded for this repository during this run. The finalizer only verified that the changed files became clean without an attributable marker; inspect the workspace before recovering or redoing the changes.
  - changed files (1):
    - 202612/rust_birth_writers.md.
Evidence locations: /home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/15/20261215005213.
Bead: bob-cli-y6.9.1
Close event: bob-cli-y6.9.1:000035:issue_closed:bob-cli-y6.9.1:82aaf4782d479f06082dbeeccd3d1b5688685902aabd5723003e049e7fbf5cad

[2026-12-15T11:53:31Z · bob-cli-y6.9.1.land] Re-land after the first landing's stitch failed (main commit 749f0383 landed; only the plans-repo status: done edit vanished). Step 1 re-verified: all three phases closed (y6.9.1.1 b779151f, y6.9.1.2 7751698e, y6.9.1.3 840f9e6a) with every note addressed per land note #1; source still matches plan:202612/rust_birth_writers.md (task_instants::stamp_birth is the one placement path; capture/project-note/Task Split/req carry/ref create/book births take one gesture clock; Keep uses Keep's instant; gmail, recurring lines, scans, drains, reopens, promotions stay date-only). Step 2 integration since the first landing: c4aed87a (y6.12 note-stamp gate) reads the owner's birth via task_instants(...).created.minute, consuming this epic's companions with no duplicate parser; 5d567bb9 (y6.10.1.1 close pair) places closed_at through the same place_instant and its golden tests cover born lines carrying created_at plus a close minute; 8f8f0dfc and 2a10fd6b docs replayed capture bytes against the current binary (companions shown). No conflicts or duplication found, so no further edits were needed. Gates at HEAD 2a10fd6b: just check exit 0 (15892 passed, 0 failed). Smoke test on a fresh build (BOB_NOW=2026-12-15 06:30:12, TZ=America/New_York): plain capture got [created_at:: 2026-12-15T06:30] [created::2026-12-15], %f put it between [fresh::] and [created::], [repeat:: every day] stayed date-only, and bob task tidy found 0 repairs. (A first smoke run used a stale Dec 7 target/debug/bob outside CARGO_TARGET_DIR; that was ignored.) Follow-up triage is unchanged from note #1: bob-cli-yf (bench_capture A/B noise) filed; the duplicate #[test] and the capture-syntax doc gap fixed in 749f0383; DISCOVERED ISSUE notes on bob-cli-y6 for the bob-plugins task_split SP70-SP74 input.now copy and for the capture ref-job/Keep-link reading-task minute decision; a docs bob-task fence minute renderer was declined (cards are not byte claims). epic-symbols: none.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.9.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md) | [bob-cli-y6.9.1](bob-cli-y6.9.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`749f038`](https://github.com/bobs-org/bob-cli/commit/749f0383383c99e8d24eb2de752adff0e69f1eb5) | test(agents): pin a capture-born birth minute through bob agents bind | [bob-cli-y6.9.1](bob-cli-y6.9.1.md) | 2026-12-15 05:07:03 EST |
| bob-cli--plans | [`bob-cli--plans@c01e1ce`](https://github.com/bobs-org/bob-cli--plans/commit/c01e1ce04f3f4201d8ab0b8a645244254031f5ea) | chore(plans): mark rust\_birth\_writers done after bob-cli-y6.9.1 lands | [bob-cli-y6.9.1](bob-cli-y6.9.1.md) | 2026-12-15 06:54:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.9.1.1][1] | Need epic decisions and notes | 1 |
| read-by | [agent:bob-cli-y6.9.1.2][2] | Need epic decisions and notes | 1 |
| read-by | [agent:bob-cli-y6.9.1.3][3] | Need epic decisions and notes | 1 |
| read-by | [agent:bob-cli-y6.9.1.land][4] | Need the epic scope, children, and linked plan file | 2 |
| read-by | [agent:bob-cli-y6.land][5] | Need nested child epic scope, children, and landing notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
