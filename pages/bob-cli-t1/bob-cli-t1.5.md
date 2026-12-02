# Bead: bob-cli-t1.5 — One shared request context for capture --dry-run

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.5` · **Size:** medium
**Created:** 2026-12-02 09:13:15 EST · **Closed:** 2026-12-02 11:42:24 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

preview: make one capture --dry-run share a single theme Catalog (key-narrowed where possible), one Tasks-plugin settings read, one note catalog, and one link-resolver index across plan_budget's before and after CloseVaults, without changing the planner or skipping plan_budget. Counter guards pin the load counts.

## Notes

[2026-12-02T16:38:39Z · bob-cli-t1.5] Athena release A/B (installed vs new, BOB_DIR=~/bob, 5 runs/1 warmup): dry-run-plain 10.3/11.2ms->11.1/14.3ms 894B identical; dry-run-typed 55.1/278.1ms->22.3/23.6ms 1298B identical; dry-run-link 148.9/545.8ms->46.7/50.0ms 1783B identical; dry-run-start 180.8/196.9ms->20.7/23.8ms 1735B identical. Guards in capture/tests/preview_context.rs pin <=1 settings/catalog/note-catalog/resolver per dry-run. Mac numbers owed (no roost), left for accept.

[2026-12-02T16:38:49Z · bob-cli-t1.5] PROPOSED FOLLOW-UP: just check stays red on clean base from pre-existing clippy collapsible_if in capture_drawers.rs:491,648 and relation_labels/scan.rs:224,490 plus docs-check word budgets (plugins/validation.md, capture-syntax.md); no new violations from preview phase

[2026-12-02T16:42:24Z · bob-cli-t1.5] Shared request context: per-thread lazy caches share 1 settings read, 1 theme Catalog, 1 resolver index per dry-run (note catalog already per-batch). Guards in preview_context.rs pass; byte-identical (894/1298/1783/1735B). A/B: plain noise, typed 55/278->22/24ms, link 149/546->47/50ms, start 181/197->21/24ms. Runbook updated. just check red pre-existing (clippy collapsible_if, docs budgets) recorded as follow-up.

## Dependencies

- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.3](bob-cli-t1.3.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.4](bob-cli-t1.4.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.5/README.md) | [bob-cli-t1.5](bob-cli-t1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4bba352`](https://github.com/bobs-org/bob-cli/commit/4bba352171b7a122276a72a31aeaaaed0f6d0cee) | perf(capture): share one request context for capture --dry-run | [bob-cli-t1.5](bob-cli-t1.5.md) | 2026-12-02 11:43:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.5][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.5/README.md

<!-- sase:referenced-by:end -->
