# Bead: bob-cli-t1.11 — Narrow the main-actor keystroke surface in CapturePanelModel

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.11` · **Size:** large
**Created:** 2026-12-02 09:13:16 EST · **Closed:** 2026-12-03 02:12:47 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-main-actor: split the hot keystroke state (parse spans, completion and picker, preview) out of the 94-property CapturePanelModel into scoped observable sub-models so a keystroke stops invalidating every observed view. Move picker indexing and completion handling off the main actor behind generation guards.

## Notes

[2026-12-02T19:04:42Z · bob-cli-t1.11] Planning audit: no prior work notes on this phase; linked bob-mac-capture at eb6d9ef4 already contains mac-hold and scheduling work. The remaining broad observable state, rebuilding plainDraft getter, and main-actor presentation preparation are still present. Authored and validated sase_plan_capture_main_actor.md as a four-phase serial child epic (editor_state, preview_state, completion_state, presentation_worker), with the child land agent responsible for verified completion of this phase only. No implementation or memory files changed. No epic-symbol entries currently belong to bob-cli-t1.11.

[2026-12-03T07:13:32Z · bob-cli-t1.11.1.land--5] Verified mac-main-actor: scoped editor/parse, preview, and completion/picker observation; cached plainDraft at text-change boundaries; off-main picker indexing and completion shaping behind generation guards. Child epic bob-cli-t1.11.1 (.1–.4 plus remaining work A–D) fulfills that phase. Held last-good picker rows with delayed dim cue and current-filter accept guards; Gap Note owner so draft/recall does not parent-broadcast; pending Close/Start labels restored with submit still refused.

Integration and gates: portable-check 3040 tests, 1 skipped. macos-ci-check snapshot SHA 231221f80d832ee82a538ad88c9d5cc1a830b222 tree 84d95416d419807ecea96eb941d53b15dac18d78 (same tree as 84d1410c); run https://github.com/bobs-org/bob-mac-capture/actions/runs/47052034309. Lint, Build, Test, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall all succeeded.

Live Mac paint timings remain bob-cli-t1.14. Containing epic bob-cli-t1 and plan:202612/capture_panel_latency.md stay open/wip.

## Dependencies

- **Depends on:** [bob-cli-t1.10](bob-cli-t1.10.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.13](bob-cli-t1.13.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) | [bob-cli-t1.11](bob-cli-t1.11.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.11.1.land--5][1] | Need parent phase scope and status before nested landing | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.land.md

<!-- sase:referenced-by:end -->
