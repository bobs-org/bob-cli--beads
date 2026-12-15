# Bead: bob-cli-t6.8.1.3 — Gate on hosts, re-parent the six areas, and record the decision

[Bead Pages](../README.md) / [bob-cli-t6.8.1](bob-cli-t6.8.1.md) / bob-cli-t6.8.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.md) · **Assignee:** `bob-cli-t6.8.1.3` · **Size:** medium
**Created:** 2026-12-02 20:20:57 EST · **Closed:** 2026-12-03 06:06:24 EST
**Plan:** [202612/areas\_reroot.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/areas_reroot.md)

## Description

vault-reroot: wait until bob-host-currency shows every host current, then rewrite the six parents in one pass, remove the orphaned catalog from area.md, update root.md's paragraph, run bob areas sync, verify against baselines, write the accepted memory changes, and record follow-ups.

## Notes

[2026-12-03T09:32:59Z · bob-cli-t6.8.1.3] Host gate step 0 (2026-12-03 ~04:40 EST), bob-host-currency --probe areas-vault-root --plugin bob-ledger-tools=bob-areas-vault-root-v1: athena bob current + marker current; mac bob current + marker current; apollo bob current (just install-all rebuilt it from b246aedf at 09:24 UTC) but bob-ledger-tools marker MISSING (1.183.0). The first run also reported apollo and mac probes failed because non-interactive SSH PATH lacks ~/.cargo/bin; both passed when bob was run from ~/.cargo/bin, and the script now appends ~/.cargo/bin as a PATH fallback (shellcheck clean, just check-scripts green). apollo has a .bob-deploy.json stamp from an uncommitted build (bob-cli_10 linked bob-plugins at 22c3cf6, deployed on apollo 2026-12-02T00:27Z); no bob-plugins commit holds that main.js, so sync refuses without -F. apollo runs no Obsidian. Proposed `bob plugins sync -p bob-ledger-tools -F` on apollo or an excuse through /sase_gate; NO vault change made yet.

[2026-12-03T10:56:11Z · bob-cli-t6.8.1.3--1] Host gate PASSED (2026-12-03 ~06:00 EST) after Bryan chose sync: apollo bob-ledger-tools force-synced from bob-plugins b3d5b357 (backups under ~/.local/state/bob-cli/plugin-backups/20261203-055438/). Rerun of bob-host-currency --probe areas-vault-root --plugin bob-ledger-tools=bob-areas-vault-root-v1 exited 0: athena release 0.6.0 / areas-vault-root current / marker current; apollo release 0.6.0 / areas-vault-root current / marker current; mac release 0.6.0 / areas-vault-root current / marker current. Proceeding to vault-reroot steps 1-8.

[2026-12-03T10:58:48Z · bob-cli-t6.8.1.3--1] Vault re-root DONE + verified (2026-12-03 ~06:00 EST). Baseline: vault-sync healthy (local=remote 521ce498, no conflicts), ~/bob clean, root.md had NO ## Areas yet (no nightly with new bob had synced); areas check showed 6 area_parent_legacy_root + root catalog missing. Edits: six areas parent "[[area]]" -> "[[root]]" (line 2 only), area.md ## Areas + callout removed and "Top-level areas hang from [[root]]." appended, root.md paragraph replaced; vault-sync committed them as e8681995a. bob areas sync committed root.md catalog only (1925645c3 "areas: sync catalogs (1 notes)"); second run "area catalogs are current". Verify vs baseline: root {path root.md, stem root, state found}; 18 areas, 6 top-level, identical depth/top/hue/hue_source/parent per path; catalogs root.md(kind root)/cash/gtd/inbox/love all current; 0 findings, `bob areas check` = "areas match the contract"; rg for [[area]] parents (excl .bob/_conflicts/_meta) empty; 77 type hues+hue_source identical; capture-targets, periods list -p, stats overview homes/theme_hues/area+root_parent parts_summary and stats worked 2026-W49 JSON identical; ready caps/counts/states identical (only JSON parent label of the six changed area->root, not shown in human output); capture --dry-run "@dev probe" targets dev.md, worktree untouched; props show root.md note_kind root, no diagnostics, no task rows; six areas no contract issues beyond baseline (body/love note_offclock_shadowed pre-existing). vault-sync local=remote=1925645c3, no conflicts.

[2026-12-03T11:05:57Z · bob-cli-t6.8.1.3--1] PROPOSED FOLLOW-UP: Retire the legacy [[area]] top-level train — once a published release contains cli-sentinel (ad296c2b) and every host is current, remove the exact area.md root edge and area_parent_legacy_root (src/native/areas/graph.rs + props contract code), the legacy `area` branch in pomodoro_themes/scan.rs root_area_hue and the JS pomodoroThemesAreasMap (279), 241af area-stem relevance, and area.md as a tree-walk sentinel if nothing else parents it. The vault has zero [[area]] parents as of vault commit 1925645c3.

[2026-12-03T11:06:02Z · bob-cli-t6.8.1.3--1] PROPOSED FOLLOW-UP: just docs-check lint fails only on docs/reference/plugins/bob-navigation-hotkeys.md at 6077 words (cap 6000) — file untouched here and over budget on clean base (already recorded on bob-cli-t6.7 per plan; cite, do not fix). The stages lint gates (gen drift, strict build, offline lychee links) were run directly and pass with this change.

[2026-12-03T11:06:06Z · bob-cli-t6.8.1.3--1] PROPOSED FOLLOW-UP: sase memory init warns about unresolved links [[task-drawer]] and [[task-type]] in sase/memory/decisions/capture-sigils-say-where-what-how.md (pre-existing; likely glossary:task-drawer / glossary:task-type) — outside this phases memory authorization.

[2026-12-03T11:06:11Z · bob-cli-t6.8.1.3--1] No host was excused: apollo was force-synced through the gate (sync), so no excused-host follow-up is needed. Memory written per accepted decisions only: new decisions:areas-hang-from-the-vault-root; decisions:theme-hue-is-config-pin-exempt-area-hash marked superseded-in-part with back-link; glossary:area-note and glossary:root-card updated. sase memory init clean for touched files; just docs-gen regenerated docs/develop/decisions.md and docs/reference/glossary.md.

[2026-12-03T11:06:24Z · bob-cli-t6.8.1.3--1] vault-reroot verified: host gate exit 0 on athena/apollo/mac (bob 0.6.0, areas-vault-root current, bob-areas-vault-root-v1 marker current; apollo force-synced via gate). Six areas re-parented to [[root]], area.md catalog removed + one sentence added, root.md paragraph replaced (vault e8681995a); bob areas sync wrote only root.md catalog (1925645c3), second run a no-op. bob areas list: root root.md found, 18 areas/6 top-level, depth/top/hue/hue_source identical to baseline, catalogs root/cash/gtd/inbox/love current, 0 findings; bob areas check clean; no [[area]] parents left. Type hues, Ready caps, capture targets, stats homes/area+root_parent totals, periods -p unchanged; capture --dry-run @dev -> dev.md; root.md note_kind root, no diagnostics/tasks; vault-sync local=remote. Memory: decisions:areas-hang-from-the-vault-root added, theme-hue record superseded-in-part, glossary:area-note + glossary:root-card fixed; memory init + docs-gen done; docs-check fails only on pre-existing bob-navigation-hotkeys budget (gen drift/build/links pass). Follow-ups recorded.

## Dependencies

- **Depends on:** [bob-cli-t6.8.1.1](bob-cli-t6.8.1.1.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t6.8.1.2](bob-cli-t6.8.1.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.8.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.3/README.md) | [bob-cli-t6.8.1.3](bob-cli-t6.8.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e43c9a6`](https://github.com/bobs-org/bob-cli/commit/e43c9a6c4af926238d97424b49f63840c3dc6397) | chore(dev): let bob-host-currency find bob in ~/.cargo/bin over SSH | [bob-cli-t6.8.1.3](bob-cli-t6.8.1.3.md) | 2026-12-03 04:34:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.8.1.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-t6.8.1.3--1][1] | Need the phase scope, design file, and prior notes before continuing vault-reroot after the gate passed | 1 |
| read-by | [agent:bob-cli-t6.8.1.land--1][2] | Capture the final phase triage and live-vault rollout evidence in the parent epic close note | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md

<!-- sase:referenced-by:end -->
