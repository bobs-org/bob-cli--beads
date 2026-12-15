# Bead: bob-cli-wm.1 — Four task-home scope kinds, role classifier, and home row detail in bob

[Bead Pages](../README.md) / [bob-cli-wm](README.md) / bob-cli-wm.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8w.plan` · **Assignee:** `bob-cli-wm.1` · **Size:** medium
**Created:** 2026-12-10 09:09:12 EST · **Closed:** 2026-12-10 11:04:32 EST
**Plan:** [202612/task\_home\_route\_scopes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_home_route_scopes_1.md)

## Description

home-scopes: bob-cli leaf/root/project/area RouteScopeKind arms and loader slugs, a snapshot-backed HomeResolver role classifier proved at parity with keep-moving and Stats, the four scoped domains including inbox areas, header description/broader/legend fields, breadcrumb/summary/role row detail, cross-epic dependency edges and coordination notes on bob-cli-we, docs, and bench.

## Notes

[2026-12-10T16:04:25Z · bob-cli-wm.1] PROPOSED FOLLOW-UP: bench_capture A/B lanes run cold for freshly built binaries — the vault snapshot cache is keyed per binary build, so seeding each private cache from the live cache (written by the installed bob) leaves both binaries cold (~6.6k vault opens, ~550 ms p50 for `@` on apollo). One writable `capture-targets` scan per binary before discovery drops `@` to ~460 opens / ~320 ms. Have the script warm each binary that way (or document it), and consider permanent opt-in `scope-N` route-scope lanes; wm.1 used an out-of-tree driver that monkeypatched both.

[2026-12-10T16:04:32Z · bob-cli-wm.1] home-scopes done. Leaf/Root/Project/Area RouteScopeKind arms, loader slugs + warning copy, four refusal rows; route_scope gains description (all kinds), broader (leaf->project, area->root when configured), legend. Domains filter the warm capture-targets inventory; inbox row classified by its note; root.md never a row. Roles from HomeResolver over IndexedHomeSource::from_snapshot, gated by CompletionInventoryOptions.with_roles (only @leaf/@root/@project pay). Home rows carry breadcrumb/summary/status/role. Verified: fixture parity with keep_moving::is_leaf_project on every open project and Stats root_parent for every reported root; parent-is-project shortcut fails the fixture; four set invariants; refusal copy with zero writes in strict, --dry-run, and a mixed batch; @40, unconfigured @4, .4rel typed/pasted. Live vault counts 38/25/45/18 match the plan. Base vs new byte-identical for unset config (capture-parse, capture-complete, capture --dry-run, capture-targets) and capture-targets with scopes set; @1-@3 differ only by description+legend. Warm bench (apollo) all lanes p50 within ±7%; role pass 0.68 ms in-process, 0 extra vault opens; root:/parent: edits invalidate correctly and stay warm. just check, just lint, just docs-check green. Cross-epic edges added (wm.2/wm.3->we.4, wm.4->we.5/we.6, wm.5->we.7) and coordination notes posted on we.4, we.6, we.7.

## Dependencies

- **Blocks:** [bob-cli-wm.2](bob-cli-wm.2.md) ✓ · ⧖ 2026-12-10
- **Blocks:** [bob-cli-wm.3](bob-cli-wm.3.md) ✓ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-wm.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.1/README.md) | [bob-cli-wm.1](bob-cli-wm.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2459b82`](https://github.com/bobs-org/bob-cli/commit/2459b82755ff0c5bf9250179bc37c9fe15dc17dd) | feat(capture): add leaf, root, project, and area route scopes | [bob-cli-wm.1](bob-cli-wm.1.md) | 2026-12-10 11:31:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wm.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-wm.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.land/README.md

<!-- sase:referenced-by:end -->
