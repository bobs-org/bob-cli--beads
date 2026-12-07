# Bead: bob-cli-vg.6.1.2 — Shared reference home picker and hotkey/card routing

[Bead Pages](../README.md) / [bob-cli-vg.6.1](bob-cli-vg.6.1.md) / bob-cli-vg.6.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.md) · **Assignee:** `bob-cli-vg.6.1.2` · **Size:** medium
**Created:** 2026-12-07 03:40:44 EST · **Closed:** 2026-12-07 07:24:40 EST
**Plan:** [202612/ref\_reparent\_obsidian\_gestures.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_obsidian_gestures.md)

## Description

reparent-surfaces: reuse the Lives under presentation for one reference home picker and route Ctrl+Shift+-, managed-embed Ctrl+Shift+M, and the Ref Card through it; document and test the surfaces.

## Notes

[2026-12-07T12:24:16Z · bob-cli-vg.6.1.2] PROPOSED FOLLOW-UP: docs-check cargo failure is upstream, not this phase — the docs tool pinned bob-cli checkout fails `cargo build --locked --bin bob` (scan_plan.rs constructs ScanContext with struct-literal syntax after it gained parent_candidates; exit 101 at 95e69689). Reproduces identically with reparent-surfaces stashed. Needs a bob-cli-side fix; plugin lint itself passes (hotkeys page back under the 6000-word reference cap at 5997).

[2026-12-07T12:24:27Z · bob-cli-vg.6.1.2] PROPOSED FOLLOW-UP: add the scratch-vault real-Obsidian reparent acceptance flow alongside scripts/obsidian-ref-card-acceptance-e2e-flows.cjs (Ctrl+Shift+- moves reference/task/embed/parent together; managed-embed Ctrl+Shift+M keeps ref focus; Lives under current badge and consequence; old-binary fallback; ordinary-task Ctrl+Shift+M still uses the JS mover). Needs a display and scratch vault; in-phase verification is unit-level (34 new tests) plus a real-bob scratch-vault transport matrix (preview/apply/unchanged/refusal/move-back all decode).

[2026-12-07T12:24:40Z · bob-cli-vg.6.1.2] reparent-surfaces done in bob-plugins: shared RefReparentPicker (174e) behind api.openRefReparent v1 with debounced generation-guarded previews, single-mutation Enter, dirty-buffer saves, source revalidation, post-apply refresh, Esc/q/Ctrl-[ + focus restore; 682 routes Ctrl+Shift+- for exact ref notes (capability-absent guidance Notice, no local writes); 640 routes managed-embed Ctrl+Shift+M with pane/cursor retention and falls through otherwise; 249v routes Lives under to the picker when reparent is confirmed (action ref_reparent preserved through 298w adapters; Reading and no-capability paths unchanged). Verified: 34 new tests (picker 20, nav dispatch 14) + 4 extended editor tests; full test:unit 11634/11642 with the sole failure the pre-existing bob-cli-vh write-safety case reproduced identically on the clean tree; npm run validate green; docs-check lint green (hotkeys 5997/6000); real-bob scratch-vault matrix green (preview/apply/unchanged/refusal/move-back); deployed via bob plugins sync (nav ceiling rebased to 6007435 by review). Not run: test:perf (load-sensitive, pre-existing per 6.1.1; no editor extensions added), bob-cli just check (no primary-repo changes; docs-gen clean), real-Obsidian acceptance (recorded as follow-up).

## Dependencies

- **Depends on:** [bob-cli-vg.6.1.1](bob-cli-vg.6.1.1.md) ✓ · ⧖ 2026-12-07
- **Blocks:** [bob-cli-vg.6.1.3](bob-cli-vg.6.1.3.md) ✓ · ⧖ 2026-12-07

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.6.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.2/README.md) | [bob-cli-vg.6.1.2](bob-cli-vg.6.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@630aa88`](https://github.com/bobs-org/bob-plugins/commit/630aa882514ae23b900d5f0d21a530c9efe71ce1) | feat(reference): shared home picker for reference reparent gestures (reparent-surfaces) | [bob-cli-vg.6.1.2](bob-cli-vg.6.1.2.md) | 2026-12-07 07:26:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.6.1.1][1] | Check sibling phase state since it shows in_progress while blocked by mine | 1 |
| read-by | [agent:bob-cli-vg.6.1.2][2] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-vg.6.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md

<!-- sase:referenced-by:end -->
