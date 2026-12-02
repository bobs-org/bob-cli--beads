# Bead: bob-cli-t1.4 — Patch, never delete, the drawer and relation-label caches

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.4` · **Size:** medium
**Created:** 2026-12-02 09:13:15 EST · **Closed:** 2026-12-02 10:16:37 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

caches: replace whole-file cache deletion on capture commit and relation rename with patch-or-mark-stale of the touched paths. Load the drawer catalog in capture-parse only for drafts that can use it. Make TTL sweeps reread only changed files and write only on change, and hoist the theme catalog loads out of the split-candidate row loop. Counter guards cover plain and post-commit parses.

## Notes

[2026-12-02T15:13:06Z · bob-cli-t1.4] PROPOSED FOLLOW-UP: Resolve the clean-base compile errors for note_goto_query_token and task_goto_query_token in src/native/capture_language/draft.rs (owned by bob-cli-sz.1) so Rust checks and the release A/B can run. cargo test --lib plain_capture_parse_skips_the_drawer_catalog exits at E0425 before reaching tests; both error files were unchanged from the clean HEAD, and the task search found no existing duplicate.

[2026-12-02T15:14:15Z · bob-cli-t1.4] PROPOSED FOLLOW-UP: Restore docs-check headroom by trimming docs/reference/capture-syntax.md below its 6000-word cap; just docs-check fails at 6056 words on HEAD. That file is unchanged in this phase, and the task search found no task bead for this budget failure.

[2026-12-02T15:16:37Z · bob-cli-t1.4] Implemented path-specific drawer/relation cache staleness, lazy drawer catalog loading for parse drafts, write-on-change cache sweeps, and single-load split completion. cargo fmt --check and git diff --check pass. The focused cargo test cannot reach test execution because clean-HEAD E0425 errors in capture_language/draft.rs; reported to bob-cli-sz and proposed here. just docs-check is blocked by unchanged docs/reference/capture-syntax.md at 6056/6000 words; proposed here. No release A/B was possible without a buildable current binary. epic-symbol check found no leftovers.

## Dependencies

- **Depends on:** [bob-cli-t1.1](bob-cli-t1.1.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.5](bob-cli-t1.5.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.4/README.md) | [bob-cli-t1.4](bob-cli-t1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cbf6980`](https://github.com/bobs-org/bob-cli/commit/cbf6980a4a92ff5d7feb9fc8f78dc1c556b4779c) | perf(capture): retain touched cache facts across writes | [bob-cli-t1.4](bob-cli-t1.4.md) | 2026-12-02 10:17:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.4][1] | Need the phase scope, design file, decisions, and prior notes before implementing this assigned bead | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.4/README.md

<!-- sase:referenced-by:end -->
