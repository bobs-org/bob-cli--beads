# Bead: bob-cli-pl.6 — The settings group in =+, ghost rows, simple stages, and == registration (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-pl](README.md) / bob-cli-pl.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.5y.linker.w1` · **Assignee:** `bob-cli-pl.6` · **Size:** large
**Created:** 2026-11-22 20:56:40 EST · **Closed:** 2026-11-25 18:10:15 EST
**Plan:** [202611/area\_project\_cards.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/area_project_cards.md)

## Description

editor-settings: add the AREA/PROJECT SETTINGS group with ghost rows and clear-to-inherit, the ^prj handoff rows, locked and managed groups, the summary, ready cap, review interval, capture names, and Stats root stages, == on area/project notes, and the degraded mode.

## Notes

[2026-11-25T23:10:33Z · bob-cli-pl.6.1.land] Closed with child epic bob-cli-pl.6.1 by its land agent. Verified the editor-settings scope against plan area_project_cards.md (Phase editor-settings): AREA/PROJECT SETTINGS group from the contract, with rename/reorder/kind change guarded on synthetic rows; ghosts with Enter-to-override and Ctrl+D setting.clear plus inverse-op undo; dry-run effects rendered; Summary/Ready cap/Review/Capture names/Stats root stages; generic stages for Hue/Default type/Clock and a link-capable prose stage for Lives under until pl.7/pl.8; ^prj handoff rows, locked identity/status, and the Bob-managed fold; == registration after bank/album/record with Settings and policy chips routed by setting id; degraded mode without props_contract_v1. Unit suites and real-Obsidian acceptance (6.1.5: 363/363) cover it. Docs: property-editor.md 'Area and project settings', bob-ledger-tools.md/area-and-project-cards.md keys, architecture.md seam. The seam for pl.7/pl.8 is propertyEditorRegisterSettingStageHandler(id, handler) behind propertyEditorResolveSettingStage(entry). The retired =+ wording is superseded by bare + (bob-cli-pf note #3). Containing epic bob-cli-pl left to its land agent.

## Dependencies

- **Depends on:** [bob-cli-pl.3](bob-cli-pl.3.md) ✓ · ⧖ 2026-11-22
- **Depends on:** [bob-cli-pl.4](bob-cli-pl.4.md) ✓ · ⧖ 2026-11-22
- **Blocks:** [bob-cli-pl.7](bob-cli-pl.7.md) ✓ · ⧖ 2026-11-22
- **Blocks:** [bob-cli-pl.8](bob-cli-pl.8.md) ✓ · ⧖ 2026-11-22

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-pl.6.1.3][1] | Need enclosing epic DECISIONS for area/project settings | 1 |
| read-by | [agent:bob-cli-pl.6.1.land][2] | Confirm the parent phase closed with the child epic | 2 |
| read-by | [agent:bob-cli-pl.8][3] | Check dependency phase completion | 1 |
| read-by | [agent:fx][4] | Map the pl epic dependency graph | 1 |
| read-by | [agent:research.6h.cld][5] | Determine which phases landed before epic cancel | 1 |
| read-by | [agent:research.6h.gem][6] | Audit exact done vs canceled status of every phase in canceled epics pl and q6 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pl.6.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pl.6.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pl.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.fx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.gem/README.md

<!-- sase:referenced-by:end -->
