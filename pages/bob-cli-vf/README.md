# Bead: bob-cli-vf — Highlights ⌘S scans only the saved PDF

[Bead Pages](../README.md) / bob-cli-vf

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8a.plan.md) · **Assignee:** `bob-cli-vf.land`
**Created:** 2026-12-06 21:42:35 EST · **Closed:** 2026-12-07 12:01:56 EST
**Plan:** [202612/highlights\_cmd\_s\_scoped\_ref\_scan.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_cmd_s_scoped_ref_scan.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/highlights_cmd_s_scoped_ref_scan.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:e81a3826873d5d901389e232 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_cmd_s_scoped_ref_scan.md

<!-- sase:links:end -->

## Description

Saving a library PDF in Highlights syncs just that PDF in about a second without freezing Highlights or forcing a reload of the open tab, and every remaining full bob ref scan stops rebuilding the whole-vault parent list per archived PDF.

## Notes

[2026-12-07T13:03:11Z · bob-cli-s9.19.7.3.1.land] DISCOVERED ISSUE: bob-cli master 95e69689 does not compile. Phase .1 (95e69689) added private fields to highlights_ref::model::ScanContext (src/native/highlights_ref/model.rs:654: parent_candidates OnceLock, plus #[cfg(test)] parent_candidate_scans). Phase .2's scoped-scan path (e2753506, an ancestor) still builds ScanContext with struct literals at src/native/highlights_ref/scan_plan.rs:1292 and :1340 ({index, invocation_date} only), so rustc fails: 'cannot construct highlights_ref::model::ScanContext with struct literal syntax due to private fields' (2 errors, crate bob-obsidian lib). Reproduced 2026-12-07 ~12:40Z by bob-plugins npm run docs:check, which runs cargo build --locked --bin bob on a clean bob-cli clone at 95e6968; origin/master has no newer fix. Likely fix: build both scoped contexts through a ScanContext constructor (e.g. a with_invocation_date variant of ScanContext::build) so the lazy cache starts empty. Found by the bob-cli-s9.19.7.3.1 land agent, which did not cause it and made no bob-cli source change.

[2026-12-07T13:19:11Z · bob-cli-vf.land] LAND AUDIT (2026-12-07, before repair tale): Read epic note #1; all notes on vf.1 (#1-3), vf.2 (#1-5), vf.3 (#1-7); the accepted plan; every governing decision; Rust commits e2753506 and 95e69689 plus actual scan/parent/test code; Mac 5cdf1490 implementation/tests. Epic note #1 is resolved in source by f159d8e1: both scoped contexts now call ScanContext::build_on. vf.2 stitch failure (#4) was repaired by its replay e2753506; parent_reverts was retained beside scope. Parent-once OnceLock/read-only/lazy-reopen code and its scaling/cache regressions match vf.1 reports. All final reviewer branches are implemented (drop -a on save; skip unknown; -p; FSEvents-first; xlib full fallback). Reviewed drift since creation, broader than first epic commit: task-move/reparent 3fb73444/54e5f56f/4816230f/e0af0904 (including fix 1300db26), album fix 2d96ff35, constructor integration f159d8e1; Mac 5408dc51 Change Parent contracts coexist with scoped fetching. No branch/PR merge remains. Remaining epic-owned defects found by source review: (1) scoped capture_pre_scan_evidence/capture_scan_evidence still call capture_shared_inventory, which walks xlib unconditionally before apply_scoped_membership_override discards its results; scope must reach the collectors, including classify/refresh/rebuild. (2) deactivate/terminate before an in-flight hold response misses the flush because only the inactive edge drains existing holds. (3) hold clearing uses requested origin instead of actual receipt scope, so an old-bob full fallback can retain unrelated stale holds; failed full responses can discard pending holds. Repair tale will add deterministic regressions, retain reparent integration, run just check and Mac gates, then perform this epic close itself. No source changes or fresh just check run in this audit turn; prior phase gates are evidence, not claimed reruns. The 34.31s single-PDF measurement in vf.2 remains a missed original target, with vault-wide Markdown/index cost explicitly deferred by the accepted plan. No --epic-symbol entries, no parent_bead, and no symvision recipe currently exist.

[2026-12-07T13:20:03Z · bob-cli-vf.land] FOLLOW-UP TRIAGE (complete before proposing repair tale): Used /sase_new_task, searched all statuses by symbols and semantics, swept all 84 tasks created in the last week, inspected 21 active epic scopes and plausible existing tasks. vf.1 #2: DECLINED separate tasks for duplicate #[test] at capture_project_note.rs:1115-16 (2393e8a6, September) and noop front.clone() at records/render.rs:3544 (2f80442b, November): confirmed test-only advisory warnings predating vf, no gate or product failure; do not reopen the closed mechanical-lint task bob-cli-v, whose accepted scope leaves other classes advisory. vf.2 #2: DECLINED stale 6002-word docs report because vf.2 #5 records docs-check passing after the replay; no current failing evidence. vf.3 #2: added +1 with proposing-phase evidence to bob-cli-u9 (P1/P4 full-scan stages and scoped latency) and bob-cli-ne (P3/per-PDF reuse); these existing tasks own the requested remediation, so no new umbrella. vf.3 #3: created ready feature tasks bob-cli-vk (large, profile/shrink only safe non-PDF work in coordination), bob-cli-vl (medium, GUI full-scan utility QoS), bob-cli-vm (large, safe post-write tick refs fingerprint settlement), bob-cli-vn (medium, skip targeted no-op list/plan refresh without losing watcher changes). DECLINED standalone needs_persist ping-pong and panel-timeout tasks: no reproducer identifies a cache defect and no measured replacement timeout is justified; recorded both as profiling questions on u9. vf.3 #4: DECLINED note-first split for now exactly as accepted plan says: no post-landing held-save lag report; fix the in-scope deactivate race instead. vf.3 #5: +1 to existing bob-cli-v4 with attempt-1 failure and attempt-2 pass; its claimed absence of a duplicate was stale. vf.3 #7: created ready small flake bob-cli-vo, precise HUD node and source timing assumptions, evidence file:explicit:e81a3826873d5d901389e232 from actual attempt-2 log. Mac Build passes, but exact-SHA CI is not green (HUD node red). The identical-tree snapshot suite passed; serial AppKit reproduction is unverified. None of these external follow-ups is caused by vf or a credibly causal still-open epic; the three scope/hold defects remain vf work in the repair tale. Every proposed entry has a disposition; preserve this note in the eventual close note.

[2026-12-07T13:21:44Z · bob-cli-vf.land] FINAL DRIFT CHECK: fetched both origins before proposal. bob-cli advanced only to 1ee82527 (Ref Card glossary and generated docs now route residence to bob ref reparent); reviewed through audited glossary read and fast-forwarded the clean checkout. No scan code changed. Mac remains 5cdf1490. The repair tale validates with zero warnings and contains all triage outcomes plus concrete epic close/plan-done instructions; epic stays open until that tale finishes.

[2026-12-07T13:26:35Z · bob-cli-vg.6.1.land] FOLLOW-UP TRIAGE from bob-cli-vg.6.1.2 #1: its docs-check cargo failure at 95e69689 is the same scoped ScanContext constructor integration issue in this epic note #1. Lander verified f159d8e1 now constructs both prepare_scoped_from_inputs_once contexts through ScanContext::build_on; your note #2 also records source resolution. Declined a new task as already fixed in source; final compile/docs gates remain in the reparent landing tale.

[2026-12-07T17:01:56Z · bob-cli-vf.land] Landing closeout for bob-cli-vf. Phases .1/.2/.3 were already closed. This tale inherited the epic itself.

Scope isolation: ScanScope now reaches capture_shared_inventory. Pdfs membership is the selected paths and xlib is empty from the outset (no collect_xlib_membership / full lib walk then erase). Scoped Markdown skips the xlib tree; archive-pair census skips PermissionDenied only on xlib dirs so readable lib/xlib notes stay in the census. Full scans still walk xlib first so an unreadable intake queue is reported. validate_scoped_output_collisions, selected fingerprints, removals, lock order, refresh/rebuild budget, pending-overwrite safety, receipts, and scan-finished signaling are preserved. Reparent parent_reverts remains beside scope.

Held-save race: HighlightsSaveKeyMonitor fires inactive/active edges after the first observation. RefsLibrary.pendingInactiveFlush records deactivate during an in-flight save scan and consumePendingInactiveFlush queues one coalesced targeted retry when the response arrives. highlightsBecameActive drops a pending flush. rememberEditorActiveHolds uses the receipt's actual scope (nil = full, including old-bob fallback) to clear then union editor_active; failed responses never discard outstanding holds. Wired through monitor/model/library. Coexists with Change Parent write-busy lane (isWriteBusy / queueFollowUpScan) after rebasing onto 57c9e886.

Gates: cargo unit+CLI scoped regressions; pair_indexes_match restored after PermissionDenied-only xlib skip; sase tool run check 0d1833feae774805dc56396dbb02129b succeeded (just check, EXIT 0); earlier athena just portable-check 0; Mac scratch bundle.sh + typecheck-tests PASS after Change Parent rebase (including 57c9e886); Scripts/macos-ci-check PASS on snapshot 131cbfeab1458b9fe0543dfd6948ca15efebd88a run 47864628663 (Lint, Build, Test, Bundle, smoke, install). Did not claim the original ~2s scoped goal; vf.2 measured 34.31s. No Cargo.toml/CHANGELOG edits; Mac app not deployed.

Follow-up dispositions (unchanged; none caused by vf):
- vf.1 #2 declined: advisory duplicate #[test] and noop str clone; do not reopen bob-cli-v
- vf.2 #2 declined: stale docs word-budget; vf.2 #5 docs-check passed after replay
- vf.3 #2 corroborated bob-cli-u9 (full-scan profile) and bob-cli-ne (per-PDF reuse)
- vf.3 #3 created bob-cli-vk/vl/vm/vn; needs_persist and panel timeout stay profiling notes on u9
- vf.3 #4 note-first deferral declined pending observed post-landing lag
- vf.3 #5 corroborated bob-cli-v4
- vf.3 #7 filed bob-cli-vo (HUD countdown flake)
No --epic-symbol entries. No parent_bead. No just symvision recipe. No --force.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vf.1](bob-cli-vf.1.md) | Resolve reading-task parents lazily, once per scan | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-vf.2](bob-cli-vf.2.md) | Add a repeatable PDF selector to bob ref scan | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-vf.3](bob-cli-vf.3.md) | Scope the Highlights ⌘S scan to the saved PDF in Bob Mac Capture | ✓ closed | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vf: Highlights ⌘S scans only the saved PDF [closed]"]
    n1["bob-cli-vf.1: Resolve reading-task parents lazily, once per scan [closed]"]
    n2["bob-cli-vf.2: Add a repeatable PDF selector to bob ref scan [closed]"]
    n3["bob-cli-vf.3: Scope the Highlights ⌘S scan to the saved PDF in Bob Mac Capture [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vf.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.1/README.md) | [bob-cli-vf.1](bob-cli-vf.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-vf.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.2/README.md) | [bob-cli-vf.2](bob-cli-vf.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-vf.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vf.3.md) | [bob-cli-vf.3](bob-cli-vf.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-vf.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vf.land.md) | [bob-cli-vf](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e275350`](https://github.com/bobs-org/bob-cli/commit/e2753506169f2cede530e19dc1c2b1a4c6aaaad1) | feat(ref): add repeatable -p/--pdf selector to bob ref scan | [bob-cli-vf.2](bob-cli-vf.2.md) | 2026-12-07 06:09:25 EST |
| bob-cli | [`95e6968`](https://github.com/bobs-org/bob-cli/commit/95e6968999f639b7490f39cea00f998339ab31b6) | perf(ref): resolve reading-task parents lazily, once per scan | [bob-cli-vf.1](bob-cli-vf.1.md) | 2026-12-07 06:49:45 EST |
| bob-mac-capture | [`bob-mac-capture@5cdf149`](https://github.com/bobs-org/bob-mac-capture/commit/5cdf14906decf583bc3c9837dd0c1b52bc069ce8) | feat(mac-capture): scope Highlights Cmd-S scan to the saved PDF | [bob-cli-vf.3](bob-cli-vf.3.md) | 2026-12-07 07:01:00 EST |
| bob-cli | [`011c2dc`](https://github.com/bobs-org/bob-cli/commit/011c2dc5443533dc11c9a64b524d1218553094fb) | fix(ref): isolate selected-PDF scans from xlib membership walks | [bob-cli-vf](README.md) | 2026-12-07 12:06:51 EST |
| bob-mac-capture | [`bob-mac-capture@936179e`](https://github.com/bobs-org/bob-mac-capture/commit/936179e7d174c558a577b895f348fbb08dbd401c) | fix(mac-capture): settle held-save retries across deactivate races | [bob-cli-vf](README.md) | 2026-12-07 12:07:52 EST |
| bob-cli--plans | [`bob-cli--plans@c9bbea6`](https://github.com/bobs-org/bob-cli--plans/commit/c9bbea6e7c814cd23944fe8119aaac5501049d08) | chore(plans): mark Highlights scoped-scan epic and landing done | [bob-cli-vf](README.md) | 2026-12-07 12:08:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][1] | Need the epic scope; its phases .1/.2 produced a compile break on master | 1 |
| read-by | [agent:bob-cli-vf.1][2] | Check sibling phase status and epic notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s9.19.7.3.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.1/README.md

<!-- sase:referenced-by:end -->
