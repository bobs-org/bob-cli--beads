# Bead: bob-cli-t6.8.1.1 — bob-cli roots the area graph at root.md

[Bead Pages](../README.md) / [bob-cli-t6.8.1](bob-cli-t6.8.1.md) / bob-cli-t6.8.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.md) · **Assignee:** `bob-cli-t6.8.1.1` · **Size:** medium
**Created:** 2026-12-02 20:20:57 EST · **Closed:** 2026-12-02 21:32:30 EST
**Plan:** [202612/areas\_reroot.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/areas_reroot.md)

## Description

cli-sentinel: make exact root.md the area-graph sentinel and catalog host, accept legacy [[area]] top-level parents for one train with a soft area_parent_legacy_root finding, move the theme-hue top-level rule, keep the vault root out of breadcrumbs, add the areas-vault-root host probe, and update docs and tests (a ! commit).

## Notes

[2026-12-03T02:31:19Z · bob-cli-t6.8.1.1] Mac check (read-only): opened bob-mac-capture via /sase_repo and ran rg over Sources/ and Tests/. No area-sentinel or top-level-area logic: no area.md sentinel, no [[area]] parent resolution, no top-level-area ring. Hits are only test-vault fixture bytes (type: "[[area]]" in fixture-generator scripts, kind:"area" in bob JSON fixtures consumed from bob-cli) and generic "top-level" wording in docs. Expect none, found none. -r Record the phase-9 Mac read-only check

[2026-12-03T02:31:55Z · bob-cli-t6.8.1.1] PROPOSED FOLLOW-UP: docs-check budget overages (reference/configuration, reference/json-outputs, reference/plugins/bob-ledger-tools, reference/plugins/bob-navigation-hotkeys, reference/vault-format) reproduce identically on clean base (vault-format 6092 words base vs 6091 with this change); recorded on bob-cli-t6.7 per plan — cite, do not fix. -r Record pre-existing docs-check failure as follow-up

[2026-12-03T02:31:59Z · bob-cli-t6.8.1.1] PROPOSED FOLLOW-UP: install_ui live test test_real_cargo_install_transcript_uses_correct_phases_and_hides_chatter fails identically on clean base (StopIteration on "compiling dependencies 87/235"); unrelated to cli-sentinel (no shared code). -r Record pre-existing check-scripts failure as follow-up

[2026-12-03T02:32:04Z · bob-cli-t6.8.1.1] PROPOSED FOLLOW-UP: pomodoro_themes unchanged_ttl_sweep_does_not_rewrite_theme_cache_views fails identically on clean base ([3,3,3] vs [2,2,2]); pre-existing, unrelated to the defaults VERSION 2->3 bump. -r Record pre-existing theme test failure as follow-up

[2026-12-03T02:32:08Z · bob-cli-t6.8.1.1] PROPOSED FOLLOW-UP: just check clippy gate denies collapsible_if/items_after_test_module in untouched files (albums, capture, relation_labels); no denied lint in areas, snapshot, pomodoro_themes, note_catalog, transclusion, or props/contract — pre-existing clippy-version drift. -r Record pre-existing clippy failures as follow-up

[2026-12-03T02:32:30Z · bob-cli-t6.8.1.1] cli-sentinel done: root.md is the area-graph sentinel with [[root]] top-level edges and a one-train area_parent_legacy_root warning; theme hue accepts root/root.md plus legacy area with cache VERSION 3; vault root omitted from breadcrumbs and transclusion parent labels; areas-vault-root host probe passes against the built binary (root.md/top_level 1, legacy attaches with soft warning); areas + note_catalog + themes + props + transclusion suites green; docs updated with docs-gen clean; remaining just check/docs-check reds reproduce identically on clean base and are recorded as PROPOSED FOLLOW-UPs; Mac has no sentinel logic.

## Dependencies

- **Blocks:** [bob-cli-t6.8.1.3](bob-cli-t6.8.1.3.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.8.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.1/README.md) | [bob-cli-t6.8.1.1](bob-cli-t6.8.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ad296c2`](https://github.com/bobs-org/bob-cli/commit/ad296c2bab952c18829a39f5b4d2c13075156466) | feat(areas)!: root the area graph at the vault root root.md | [bob-cli-t6.8.1.1](bob-cli-t6.8.1.1.md) | 2026-12-02 21:33:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.8.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-t6.8.1.2][2] | Need cli-sentinel status before plugins work | 1 |
| read-by | [agent:bob-cli-t6.8.1.3][3] | Check what prior phases landed and their notes | 1 |
| read-by | [agent:bob-cli-t6.8.1.3--1][3] | Need the cli-sentinel commit SHA to cite as evidence in decisions:areas-hang-from-the-vault-root | 1 |
| read-by | [agent:bob-cli-t6.8.1.land--1][4] | Re-read phase .1 notes for new follow-ups and required triage before closing Areas re-root | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.3.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md

<!-- sase:referenced-by:end -->
