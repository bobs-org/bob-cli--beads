# Bead: bob-cli-t6.8.1 — Areas re-root: the six top-level areas hang from root.md

[Bead Pages](../README.md) / [bob-cli-t6.8](bob-cli-t6.8.md) / bob-cli-t6.8.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.md) · **Assignee:** `bob-cli-t6.8.1.land`
**Created:** 2026-12-02 20:20:57 EST · **Closed:** 2026-12-03 07:10:02 EST
**Plan:** [202612/areas\_reroot.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/areas_reroot.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/areas_reroot.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/areas_reroot.md

<!-- sase:links:end -->

## Description

The six top-level areas (body, cash, dev, gtd, job, love) take parent "[[root]]". root.md, found by its exact path, becomes the area-graph sentinel and hosts the bob-owned ## Areas catalog. The Root Card's Areas cabinet goes live, and area.md becomes a pure type note. Hues, Ready caps, root-parent attribution, @routes, and Stats roots do not change.

## Notes

[2026-12-03T07:59:21Z · bob-cli-t2.land] DISCOVERED ISSUE (bob-cli-t2.land, master eb75da6f): ad296c2b (bob-cli-t6.8.1.1) updated src/native/areas/tests.rs but not tests/cli/areas.rs, so 9 CLI tests fail in cargo test --test cli: areas_bare_defaults_to_list, areas_check_exits_one_on_damaged_catalog, areas_check_exits_zero_when_clean, areas_list_json_golden_shape (top Null vs "area.md"), areas_nightly_runs_the_areas_step_before_projects, areas_sync_dry_run_prints_diffs_and_writes_nothing, areas_sync_reparents_kelly_under_family_in_one_commit, areas_sync_skips_damaged_host_and_applies_the_rest, areas_sync_writes_five_hosts_in_one_commit_then_noops. Fixtures still parent areas at [[area]], which now reads as unplaced/legacy root. Re-root the CLI fixtures and expectations at root.md.

[2026-12-03T11:16:17Z · bob-cli-t6.8.1.land] LANDING REVIEW, bob-cli-t6.8.1.land (bob-cli 9a592c469; bob-plugins b3d5b357; chezmoi 8af73c66): read every note on this epic and all three phases, approved plan, governing decisions, actual Rust/JS/config and commits ad296c2ba/e43c9a6c4/9a592c469, plugin c30348e4 and chezmoi 8af73c66. The plugin note cites pre-finalizer 13e52c5; the landed equivalent is c30348e4. Verified exact root.md sentinel, one-train legacy teaching warning, root catalog retention, theme VERSION 3 and matching JS rule, crumbs, live Areas cabinet, root up-stop/Top level ring, marker, and root.areas=open. Only approved memory strands plus their generated indexes/pages changed. The live installed bob areas list/check now reports root.md found, 18 areas/6 top-level, five current catalogs, zero findings. Phase .3 notes #2/#3/#8 supply all-host currency, gated deployment, baseline parity and vault commits e8681995a/1925645c3; no host was excused. No further vault edit is needed.

Integration review covered every non-epic bob-cli commit after ad296c2ba, plugin c30348e4..b3d5b357 (Gap Notes docs only), and chezmoi (no later commit). Capture RequestScope/theme TTL repair 1157a309c preserves the new theme parent rule. Gap Notes registration and docs condensation preserve the root contract. Mac through 73e49c0a has only capture cache/presentation changes and no area sentinel/parent rule under Sources/Tests. A suspected snapshot cache schema issue was ruled out: vault_cache::load_valid_envelope compares BuildIdentity (executable path and fingerprint), so changed builds invalidate old retained_body facts. No cache fix is needed.

REMAINING EPIC WORK: (1) tests/cli/areas.rs still creates area.md/[[area]] normal fixtures and asserts area.md root/catalog/diff paths. This confirms the nine failures reported in this epic note #1 and t1.15.1 #2; re-root those fixtures and preserve sorted report/change paths and dry-run/idempotence guarantees. (2) c30348e4 grew docs/bob-navigation-hotkeys.md 6051 -> 6077 words despite the plan forbidding growth of over-budget pages; trim the source plugin page below 6000 while preserving the new root navigation behavior and anchors. Plan a bounded completion tale that performs these fixes, verification and this epic/parent-phase closeout. No --epic-symbol entries currently exist; no symvision recipe is currently available. Keep this epic and its plan open until the tale closes them. Do not close containing epic bob-cli-t6; close only parent phase bob-cli-t6.8 after successful child landing.

[2026-12-03T11:19:34Z · bob-cli-t6.8.1.land] FOLLOW-UP TRIAGE COMPLETE (before proposing the completion tale):
1. Documentation budgets, proposed by bob-cli-t6.8.1.1 #2, .2 #1, and .3 #5: current bob_docs counts are configuration 5967, json-outputs 5980, vault-format 5997, bob-ledger-tools 5994, nav-hotkeys 6077. Declined new tasks for the first four: intervening d962ee6a/b246aedf and plugin 0a73f79c/b3d5b357 resolved them. Corroborated bob-cli-rs for general nav headroom. The re-root itself grew nav 6051 -> 6077 in c30348e4, so getting under cap is remaining epic work in the completion tale, not deferred to that task.
2. .1 #3 install_ui: +1 on existing bob-cli-rf identifying proposing phase and StopIteration evidence. Current single-test run passed (1.924s) without edits. Declined a duplicate task.
3. .1 #4 unchanged_ttl_sweep: declined as resolved by 1157a309c, bob-cli-t1.15.1 #3/#4; source now excludes today from the cache size comparison, and that phase reports 8832 lib tests green including this guard. No separate task.
4. .1 #5 clippy: t1 sites were repaired by 1157a309c. Subsequent t1.15.1 lint evidence narrows remaining failures to the three clip sites already tracked by ready bob-cli-tf. Declined a vague duplicate for albums/capture/relation_labels. The tale must run just check and disclose any unchanged baseline failure; no just check-full.
5. .2 #2 missing CodeMirror dependencies: reproduced both MODULE_NOT_FOUND failures, then npm ci installed the six already-declared dependencies with no source changes. The daily-context suite and all re-root plugin suites passed. Declined a product task for uninstalled dependencies. A distinct synthetic editor CPU-budget failure appeared at 13.30 ms vs 13, then passed on an unchanged-tree isolated rerun; routed it as a DISCOVERED ISSUE to active bob-cli-s9.15.1 (budget authored by .8 / b39442f3), evidence file:explicit:8692290c986564b1113c0afc. No extra task because the active epic owns that budget.
6. .3 #4 legacy train retirement: created medium feature task bob-cli-tj, refined release/host prerequisites and exact Rust/JS/removal-test scope, then marked ready. It is deliberately outside this landing because the approved contract requires one published compatibility train.
7. .3 #6 memory links: +1 on existing bob-cli-ga; audited memory read independently confirms unresolved bare task-drawer/task-type links. Declined a duplicate and made no unauthorized memory edits.
8. .3 #7 host excuse: no host was excused; decline any excused-host follow-up as inapplicable.
All nine PROPOSED FOLLOW-UP entries across the three child beads are covered above. The only epic blockers are CLI fixtures and nav documentation, recorded in the preceding landing review. The completion tale must include these triage outcomes in its final close note, then close bob-cli-t6.8.1 and only parent phase bob-cli-t6.8; bob-cli-t6 remains its own land agent responsibility.

[2026-12-03T12:10:02Z · bob-cli-t6.8.1.land--1] Areas re-root landing complete. Re-read the approved closeout plan, this epic, all three child phases, and the parent phase. The original phase requirements and the live rollout evidence remain satisfied: host currency passed on athena, apollo, and Mac; six areas were re-parented; vault commits e8681995a and 1925645c3 left the catalogs current; root.md reports 18 areas and six top-level areas with zero findings; baselines for hues, Ready caps, capture targets, Stats, periods, and props were preserved. The vault is clean and synced.

Final repair and verification:
- Updated ordinary rooted CLI fixtures and expected root/catalog paths to root.md, retained genuine [[area]] type references and child parents, preserved sorted changed-path ordering, and added a legacy-train test proving the warning, root catalog, and byte-for-byte preservation of area.md.
- Focused Areas CLI suite: 16 passed. Areas unit suite: 18 passed. Full cargo test --workspace --no-fail-fast completed with exit 0; all Areas CLI cases passed, including areas_sync_legacy_train_preserves_area_catalog_and_uses_root. No new Areas failure.
- Condensed the plugin navigation reference below its 6000-word limit while preserving its headings, anchors, and root navigation behavior. Plugin build:check passed. bob plugins sync succeeded and copied nothing.
- Docs generation and docs checks passed generation drift, strict build, lint, and URL checks; the docs test suite had 449 passes and one failure in test_every_capture_token_has_a_literal_query_at_its_heading for two slash-picker spellings. This unrelated capture grammar docs coverage issue was recorded on active epic bob-cli-tk.
- just check remains blocked at Clippy by the unchanged three collapsible_if errors in capture/pomodoro_close.rs:368 and :385 and capture_language/clip_placement.rs:489, tracked by bob-cli-tf. Full workspace tests were run separately as required and passed.
- No just symvision recipe is available in this checkout.
- Epic-symbol check returned no --epic-symbol entries.

All required phase triage is recorded here alongside the prior landing review: .1 #2, .2 #1, and .3 #5 documentation budgets were resolved except navigation, which this landing repaired; broader headroom remains corroborated on bob-cli-rs. .1 #3 was corroborated on bob-cli-rf and the isolated installer run passed without edits. .1 #4 TTL behavior and the t1 clippy sites were fixed in 1157a309c / bob-cli-t1.15.1. .2 #2 missing CodeMirror dependencies were resolved by npm ci; its 13.30 ms CPU budget failure passed an unchanged-tree isolated rerun and was routed to bob-cli-s9.15.1. .3 #4 compatibility retirement remains on ready task bob-cli-tj; .3 #6 unresolved memory links were corroborated on bob-cli-ga; .3 #7 needed no follow-up because no host was excused. The legacy [[area]] train remains until a published release and current-host confirmation. All three child phases are closed, all original requirements are met, and no epic scope remains.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md) | [bob-cli-t6.8.1](bob-cli-t6.8.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e8c5aa7`](https://github.com/bobs-org/bob-cli/commit/e8c5aa74eaff0d893f3283f0b0f3e5dd3fa91a31) | test(areas): re-root CLI fixture expectations | [bob-cli-t6.8.1](bob-cli-t6.8.1.md) | 2026-12-03 06:56:25 EST |
| bob-plugins | [`bob-plugins@751dc49`](https://github.com/bobs-org/bob-plugins/commit/751dc496255ebd63a8abaa77d032dde2e820d491) | docs(navigation): trim hotkey reference under word cap | [bob-cli-t6.8.1](bob-cli-t6.8.1.md) | 2026-12-03 06:57:07 EST |
| bob-cli--plans | [`bob-cli--plans@fcdb14b`](https://github.com/bobs-org/bob-cli--plans/commit/fcdb14be765430ea23d4421e608796adfce7525a) | docs(plans): mark Areas re-root complete | [bob-cli-t6.8.1](bob-cli-t6.8.1.md) | 2026-12-03 07:12:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.8.1.1][1] | need parent epic scope | 1 |
| read-by | [agent:bob-cli-t6.8.1.2][2] | Need parent epic status and sibling phase progress | 1 |
| read-by | [agent:bob-cli-t6.8.1.land--1][3] | Verify child epic closure and its detailed final verification note | 2 |
| read-by | [agent:bob-cli-t6.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
