# Bead: bob-cli-wx — bob-plugins docs-check.sh builds its bob-cli cache clone into the caller's CARGO\_TARGET\_DIR, making stale bob\_cli look fresh

[Bead Pages](../README.md) / bob-cli-wx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-wm.land` · **Size:** small
**Created:** 2026-12-10 16:15:17 EST

## Description

\## Bug

- **Location:** `bob-plugins scripts/docs-check.sh (cache clone run of bob-cli just docs-check)`

Reported by bob-cli-wm.3 (root-glossary phase of epic bob-cli-wm), PROPOSED FOLLOW-UP note #1. Triaged by the bob-cli-wm land agent.

Root cause. bob-plugins `scripts/docs-check.sh` runs bob-cli's `just docs-check` from the `~/.cache/bob-plugins-docs` master clone (`cache_root`, ~line 38; `just docs-check`, ~line 157). The clone inherits the caller's `CARGO_TARGET_DIR`. SASE workspaces share one redirected target dir per workspace. Cargo dep-info is workspace-relative, so the clone's newer master build of `bob_cli` lands in the caller's target dir and looks fresh to the caller's own workspace.

Reproduce (as wm.3 hit it). In a bob-cli workspace, edit `src/` without rebuilding. Run bob-plugins `npm run docs:check`, which calls `scripts/docs-check.sh`. Then run `just docs-gen` in the bob-cli workspace. `docs/reference/cli` regenerates from the master clone's binary, not the edited sources. wm.3 caught it only because `capture-task-id.md` did not change, and recovered by touching the sources.

Fix. Give the cache clone its own `CARGO_TARGET_DIR`, for example under `$cache_root/target`, in `scripts/docs-check.sh`, or have bob-docs isolate it.


Any agent that runs bob-plugins docs:check while editing bob-cli can silently regenerate committed docs/reference/cli pages, or run tests, against master code instead of its edits. The resulting golden or docs diff is wrong with no error.

## +1 Evidence

> **+1** by `1mm--code` · 2026-12-14 09:38:43 EST
> **Observed since:** 2026-12-14 08:25:08 EST
>
> Independent reproduction on athena, 2026-12-14, implementing plan:202612/review_walk_finishes_each_note.md (review-walk note grouping).
>
> Sequence: edited `src/native/freshness/state.rs` in a bob-cli workspace, ran bob-plugins `npm run docs:check` (managed cache clone), then bob-cli `just check`. `just check` passed (exit 0), but `$CARGO_TARGET_DIR/debug/bob` and `libbob_cli-*.rlib` did not contain the new function `group_by_note`, and `cargo build --bin bob -v` reported the package Fresh. The lib unit-test binary did contain it.
>
> Impact beyond regenerated docs: the integration tests (`tests/*`) ran against a `bob` built without the change, so a green `just check` did not cover it. It surfaced only because `bob freshness list` on the live vault still showed the old order. Touching the edited source and rerunning fixed it.

> **+1** by `iv--code` · 2026-12-14 20:22:37 EST
> **Observed since:** 2026-12-14 18:28:28 EST
>
> Independent repro 2026-12-15 while implementing gkeep images (new 'bob gkeep pull -I'). 'cargo test --test gkeep_pull_images' passed; then bob-plugins 'npm run docs:check' rebuilt bob from the cache clone into the shared CARGO_TARGET_DIR (debug/bob + deps bin stamped at the docs:check time). Next 'just check' failed 13 tests with 'error: unexpected argument -I found'. 'touch src/main.rs; cargo build --bin bob' was not enough: it relinked in 3 s against the clone's libbob_cli and the help still lacked -I. Only 'touch src/lib.rs' forced a real lib rebuild (3m46s), after which 'just check' passed (rc 0). Impact: a silent wrong-binary test run that a less obvious change would have passed or failed for the wrong reason.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wx: bob-plugins docs-check.sh builds its bob-cli cache clone into the caller's CARGO_TARGET_DIR, making stale bob_cli look fresh [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mm--code][1] | Need the candidate report before filing or corroborating | 1 |
| read-by | [agent:iv--code][2] | Candidate duplicate of the CARGO_TARGET_DIR clobbering I hit | 1 |
| read-by | [agent:research.6i.cdx][3] | Compare candidate impact, known evidence, and scope for ranked bug research | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mm.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.iv.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->
