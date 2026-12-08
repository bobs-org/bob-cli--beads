# Bead: bob-cli-vg.7.1.1 — Reparent protocol, destination ranking, and card state

[Bead Pages](../README.md) / [bob-cli-vg.7.1](bob-cli-vg.7.1.md) / bob-cli-vg.7.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.md) · **Assignee:** `bob-cli-vg.7.1.1` · **Size:** medium
**Created:** 2026-12-07 03:43:21 EST · **Closed:** 2026-12-07 07:26:32 EST
**Plan:** [202612/refs\_change\_parent.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_change_parent.md)

## Description

reparent-core: add portable Refs reparent JSON and transport contracts, optional capability detection, parent-aware destination ranking, and a tested pure card state machine for preview, apply, and move-back.

## Notes

[2026-12-07T11:07:58Z · bob-cli-vg.7.1.1] reparent-core implemented in bob-mac-capture (uncommitted at this note; carried to the macos-ci-check follow-up). CaptureCore: CaptureTarget.parent (optional, tolerant decode, Sendable); CaptureRefFileUnder.reparentOrderedTargets/reparentRankedTargets (children of current parent, siblings sharing its non-nil parent, reparent last-used, cache order; dedup; current parent kept); rankedSuppliedTargets made linear with identical buckets (equivalence test vs the old filter+contains definition); BobProcessClient.decodeReport gains cancelsOnTaskCancellation (default true). RefsCore: RefsReparentModels.swift (schema-1 report types decoded leniently, RefsReparentAuthorization, RefsReparentMoveBackCommand normalizing Bob undo.argv to ref reparent -o -f json ..., problem mapping, catalog capability classifier + per-identity RefsReparentCapabilityCache with Recheck epoch, vault-scoped RefsReparentLastUsedStore); RefsReparentCard.swift (key map, pure card reducer, move-back offer); RefsReparentPresentation.swift (consequence strip, completion/move-back text); RefItem.parentRoute; RefsFetching reparentCapability/reparent/moveBack with defaults; BobRefsFetcher lanes refs-reparent-preview (cancelling, 20s), refs-reparent (non-cancelling, 120s, no task-cancel kill), refs-reparent-capability. Fixtures: real bob 0.7.0 output (see Tests/Fixtures/refs-reparent-README.md). Evidence: athena swift 6.0.3 swift build --build-tests + full swift test = 3175 tests, 0 failures (1 pre-existing skip); swift format lint exit 0, no warnings on touched lines. Linux diagnostic timing (debug, synthetic 250/1000 targets): one-letter query File-under p95 150.7ms -> 2.9ms at 1000 after the linear fix; reparent keystroke rank p95 1.4ms at 1000, 0.35ms at 250. Mac hosted timing belongs to reparent-panel. No Sources/BobMacCapture* or Tests/BobMacCapture* changes.

[2026-12-07T11:47:44Z · bob-cli-vg.7.1.1--1] Pre-landing Scripts/macos-ci-check PASSED (exit 0): https://github.com/bobs-org/bob-mac-capture/actions/runs/47807229970 on snapshot 07137db9 of the uncommitted reparent-core tree; macOS 26 SwiftPM job green on Lint, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall. Next: host commits feat(refs): add Change Parent reparent contracts, ranking, and card state; exact-SHA ci.yml watch gates the close.

[2026-12-07T12:26:32Z · bob-cli-vg.7.1.1--2] reparent-core landed in bob-mac-capture as 5408dc511d7de225338c1711823b026e7a581655 (feat(refs): add Change Parent reparent contracts, ranking, and card state), on origin/master. Pre-landing Scripts/macos-ci-check passed every step on snapshot 07137db9: https://github.com/bobs-org/bob-mac-capture/actions/runs/47807229970. Exact-SHA ci.yml run on 5408dc51 concluded success (Lint, Build, Test, Bundle, plist/signature, launch smoke, install/reinstall all green): https://github.com/bobs-org/bob-mac-capture/actions/runs/47813776049. Athena swift 6.0.3 full suite: 3175 tests, 0 failures (1 pre-existing skip). No epic symbols; Bob Refs wiring remains for bob-cli-vg.7.1.2.

## Dependencies

- **Blocks:** [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) ✓ · ⧖ 2026-12-07

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.7.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.1.md) | [bob-cli-vg.7.1.1](bob-cli-vg.7.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@5408dc5`](https://github.com/bobs-org/bob-mac-capture/commit/5408dc511d7de225338c1711823b026e7a581655) | feat(refs): add Change Parent reparent contracts, ranking, and card state | [bob-cli-vg.7.1.1](bob-cli-vg.7.1.1.md) | 2026-12-07 06:48:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.7.1.land][1] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-vg.7.1.land--c][1] | Reread closed descendant before closing parent epic bob-cli-vg.7.1 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.land.md

<!-- sase:referenced-by:end -->
