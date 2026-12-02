# Bead: bob-cli-t1 — Make the capture panel's keystroke lanes fast and keep them fast

[Bead Pages](../README.md) / bob-cli-t1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.land`
**Created:** 2026-12-02 09:13:15 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_panel_latency.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md

<!-- sase:links:end -->

## Description

Typing in Bob Mac Capture paints completion rows and settles previews within measured Mac p95 budgets. bob stops rebuilding vault-wide facts and running quadratic scans on every keystroke, commits stop deleting caches, and the panel holds the last good answer instead of blanking or killing slow lanes. A benchmark, CI counter guards, and one decisions record keep it that way.

## Notes

[2026-12-02T17:34:49Z · ha] DISCOVERED ISSUE: master is red on lint and 4 lib tests after t1 cache commits (found verifying 0a404bec, which only touches capture rewrite/alias). CI run 46928976166 on 0a404bec: (1) just lint (cargo clippy -D) fails: clippy::collapsible_if at src/native/capture_drawers.rs:491 and :648 and src/native/relation_labels/scan.rs:224 and :490 (cbf6980a, t1.4); dead_code discover_open_only at src/native/capture_dependency_tasks.rs:1057 and items_after_test_module at src/native/capture_complete/cli.rs:580 (c8974a5f, t1.6). Reproduced locally with just lint (rc 101). (2) lib tests failing beyond the known pandoc meet_route set (bob-cli-sy): pomodoro_themes::tests::unchanged_ttl_sweep_does_not_rewrite_theme_cache_views (cache view writes [3,3,3] vs [2,2,2]), relation_labels::tests::catalog_scan_prunes_vanished_vaults_and_sweeps_orphan_files ('vanished cache is primed'), prose::relocate::tests::relocation_round_trip_keeps_shortest_fragments_and_path_forms and prose::convert::inline::tests::extract_then_inline_preserves_eligible_sections (InlineRefusal stub-missing) -- all in modules last changed by cbf6980a/4bba3521. tests/cli was 4582/4582 green. Also rustc warns duplicated #[test] at src/native/capture_project_note.rs:1116 and noop clone at src/native/records/render.rs:3451.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-t1.1](bob-cli-t1.1.md) | Capture lane benchmark, baseline, and performance runbook | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.10](bob-cli-t1.10.md) | Hold the last good card and rows; never spinner-blank per keystroke | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.11](bob-cli-t1.11.md) | Narrow the main-actor keystroke surface in CapturePanelModel | ◐ in_progress | large | 2026-12-02 | 1 | 0 |
| [bob-cli-t1.12](bob-cli-t1.12.md) | Hidden-lazy refs refresh, staggered post-submit refreshes, cheaper panel show | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.13](bob-cli-t1.13.md) | App-memory snapshots for open-task pickers and type menus | ◐ in_progress | medium | 2026-12-02 | 1 | 0 |
| [bob-cli-t1.14](bob-cli-t1.14.md) | Mac acceptance, session gate verdict, and the latency decision record | ◐ in_progress | medium | 2026-12-02 | 1 | 0 |
| [bob-cli-t1.2](bob-cli-t1.2.md) | Mac keystroke signposts and the capture-perf-report script | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.3](bob-cli-t1.3.md) | Linearize the mention scan and scope mention mirrors to the edit | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.4](bob-cli-t1.4.md) | Patch, never delete, the drawer and relation-label caches | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.5](bob-cli-t1.5.md) | One shared request context for capture --dry-run | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t1.6](bob-cli-t1.6.md) | Cached dependency-task facts and opt-in open-first task payloads | ✓ closed | medium | 2026-12-02 | 1 | 2 |
| [bob-cli-t1.7](bob-cli-t1.7.md) | Lean task-bearing target scans for +, :, /, @, and \[\[ | ✓ closed | medium | 2026-12-02 | 1 | 0 |
| [bob-cli-t1.8](bob-cli-t1.8.md) | capture-related back under its 50 ms gate with counter guards | ◐ in_progress | medium | 2026-12-02 | 1 | 0 |
| [bob-cli-t1.9](bob-cli-t1.9.md) | Latest-wins lanes, zero-debounce alias handoff, one completion per gesture | ✓ closed | medium | 2026-12-02 | 1 | 3 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t1: Make the capture panel's keystroke lanes fast and keep them fast [in_progress]"]
    n1["bob-cli-t1.1: Capture lane benchmark, baseline, and performance runbook [closed]"]
    n2["bob-cli-t1.10: Hold the last good card and rows; never spinner-blank per keystroke [closed]"]
    n3["bob-cli-t1.11: Narrow the main-actor keystroke surface in CapturePanelModel [in_progress]"]
    n4["bob-cli-t1.12: Hidden-lazy refs refresh, staggered post-submit refreshes, cheaper panel show [closed]"]
    n5["bob-cli-t1.13: App-memory snapshots for open-task pickers and type menus [in_progress]"]
    n6["bob-cli-t1.14: Mac acceptance, session gate verdict, and the latency decision record [in_progress]"]
    n7["bob-cli-t1.2: Mac keystroke signposts and the capture-perf-report script [closed]"]
    n8["bob-cli-t1.3: Linearize the mention scan and scope mention mirrors to the edit [closed]"]
    n9["bob-cli-t1.4: Patch, never delete, the drawer and relation-label caches [closed]"]
    n10["bob-cli-t1.5: One shared request context for capture --dry-run [closed]"]
    n11["bob-cli-t1.6: Cached dependency-task facts and opt-in open-first task payloads [closed]"]
    n12["bob-cli-t1.7: Lean task-bearing target scans for +, :, /, @, and [[ [closed]"]
    n13["bob-cli-t1.8: capture-related back under its 50 ms gate with counter guards [in_progress]"]
    n14["bob-cli-t1.9: Latest-wins lanes, zero-debounce alias handoff, one completion per gesture [closed]"]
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
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n1 -.-> n6
    n1 -.-> n8
    n1 -.-> n9
    n2 -.-> n3
    n2 -.-> n6
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
    n7 -.-> n4
    n7 -.-> n6
    n7 -.-> n14
    n8 -.-> n6
    n8 -.-> n10
    n8 -.-> n11
    n9 -.-> n6
    n9 -.-> n10
    n10 -.-> n6
    n11 -.-> n5
    n11 -.-> n6
    n11 -.-> n12
    n12 -.-> n6
    n12 -.-> n13
    n13 -.-> n6
    n14 -.-> n2
    n14 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.1/README.md) | [bob-cli-t1.1](bob-cli-t1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.10/README.md) | [bob-cli-t1.10](bob-cli-t1.10.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11/README.md) | [bob-cli-t1.11](bob-cli-t1.11.md) | 0 |
| [bbugyi200.athena.bob-cli-t1.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.12.md) | [bob-cli-t1.12](bob-cli-t1.12.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.13/README.md) | [bob-cli-t1.13](bob-cli-t1.13.md) | 0 |
| [bbugyi200.athena.bob-cli-t1.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.14/README.md) | [bob-cli-t1.14](bob-cli-t1.14.md) | 0 |
| [bbugyi200.athena.bob-cli-t1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.2/README.md) | [bob-cli-t1.2](bob-cli-t1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.3/README.md) | [bob-cli-t1.3](bob-cli-t1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.4/README.md) | [bob-cli-t1.4](bob-cli-t1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.5/README.md) | [bob-cli-t1.5](bob-cli-t1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-t1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.6.md) | [bob-cli-t1.6](bob-cli-t1.6.md) | 2 |
| [bbugyi200.athena.bob-cli-t1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.7/README.md) | [bob-cli-t1.7](bob-cli-t1.7.md) | 0 |
| [bbugyi200.athena.bob-cli-t1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.8/README.md) | [bob-cli-t1.8](bob-cli-t1.8.md) | 0 |
| [bbugyi200.athena.bob-cli-t1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.9.md) | [bob-cli-t1.9](bob-cli-t1.9.md) | 3 |
| [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.land/README.md) | [bob-cli-t1](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5b575c3`](https://github.com/bobs-org/bob-cli/commit/5b575c3d37c702768918772c970297542a8a66e9) | feat(dev): add capture-lane benchmark and Mac/athena baselines | [bob-cli-t1.1](bob-cli-t1.1.md) | 2026-12-02 09:44:20 EST |
| bob-mac-capture | [`bob-mac-capture@1afefba`](https://github.com/bobs-org/bob-mac-capture/commit/1afefba0e7513eef8593dec405d028b6ce74f9a9) | feat(capture): add Signposts perf spans and capture-perf-report tool | [bob-cli-t1.2](bob-cli-t1.2.md) | 2026-12-02 09:44:34 EST |
| bob-mac-capture | [`bob-mac-capture@b5393e2`](https://github.com/bobs-org/bob-mac-capture/commit/b5393e280a5dac44e0d8f4cd1eaf7cac24125ee8) | perf(capture): defer hidden refreshes and stagger show work | [bob-cli-t1.12](bob-cli-t1.12.md) | 2026-12-02 10:10:32 EST |
| bob-cli | [`cbf6980`](https://github.com/bobs-org/bob-cli/commit/cbf6980a4a92ff5d7feb9fc8f78dc1c556b4779c) | perf(capture): retain touched cache facts across writes | [bob-cli-t1.4](bob-cli-t1.4.md) | 2026-12-02 10:17:57 EST |
| bob-mac-capture | [`bob-mac-capture@bb97702`](https://github.com/bobs-org/bob-mac-capture/commit/bb9770227529d69089c93871944d2aeefdc42500) | feat(capture): keep in-flight lanes and fetch one token-start pool | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 10:38:52 EST |
| bob-cli | [`4c25ad6`](https://github.com/bobs-org/bob-cli/commit/4c25ad6d1821ea47e5b4a1a1004fdafcb769a572) | perf(capture): scale mention scan and dependency graph linearly | [bob-cli-t1.3](bob-cli-t1.3.md) | 2026-12-02 10:40:46 EST |
| bob-cli | [`c8974a5`](https://github.com/bobs-org/bob-cli/commit/c8974a5f3220e8a3145d6fbbd71804de8c347d15) | feat(capture): cache dependency facts and add open-first results | [bob-cli-t1.6](bob-cli-t1.6.md) | 2026-12-02 11:35:11 EST |
| bob-cli | [`4bba352`](https://github.com/bobs-org/bob-cli/commit/4bba352171b7a122276a72a31aeaaaed0f6d0cee) | perf(capture): share one request context for capture --dry-run | [bob-cli-t1.5](bob-cli-t1.5.md) | 2026-12-02 11:43:58 EST |
| bob-mac-capture | [`bob-mac-capture@1210957`](https://github.com/bobs-org/bob-mac-capture/commit/1210957ed313a212c13e5e5266a33e8428f09d26) | fix(capture): resume cancelled lane waiters and fetch token-start pools once | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 11:46:40 EST |
| bob-cli | [`73ad962`](https://github.com/bobs-org/bob-cli/commit/73ad962f2f8c3b3eea8aa9cf65fbfeed81aca8fb) | test(capture): tolerate cache write contention in warm-cache test | [bob-cli-t1.6](bob-cli-t1.6.md) | 2026-12-02 12:18:22 EST |
| bob-mac-capture | [`bob-mac-capture@d08be92`](https://github.com/bobs-org/bob-mac-capture/commit/d08be92bea619bc5bf5fd0d2e3ac259eb21ba652) | fix(capture): seed picker filter when Bob's token-start query is empty | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 12:39:14 EST |
| bob-mac-capture | [`bob-mac-capture@eb6d9ef`](https://github.com/bobs-org/bob-mac-capture/commit/eb6d9ef4e5407e31b30e8ad2ba8220612035a16a) | feat(capture): hold the last-good preview card across keystrokes | [bob-cli-t1.10](bob-cli-t1.10.md) | 2026-12-02 13:56:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.12][1] | Check whether t1 epic already records the clean-base clippy and lib-test failures | 1 |
| read-by | [agent:ha][2] | Check whether lint/test breakage on master is caused by this epic's phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.ha/README.md

<!-- sase:referenced-by:end -->
