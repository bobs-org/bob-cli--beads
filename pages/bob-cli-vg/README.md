# Bead: bob-cli-vg — Reparent references through one shared residence rule

[Bead Pages](../README.md) / bob-cli-vg

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8b.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8b.plan.md) · **Assignee:** `bob-cli-vg.land`
**Created:** 2026-12-06 21:46:04 EST · **Closed:** 2026-12-07 21:20:21 EST
**Plan:** [202612/ref\_reparent\_residence\_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_reparent_residence_rule.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md

<!-- sase:links:end -->

## Description

Changing where a reference lives is one intuitive, reliable gesture on every surface: every Bob writer that moves a reading task updates the task, the managed embed, and frontmatter `parent:` in one write batch; `bob ref reparent` is the reference-addressed front door; reference-side gestures (Ctrl+Shift+-, Ref Card, Bob Refs) become real reparents; and the scan stops silently reverting `parent:` edits.

## Notes

[2026-12-08T01:35:16Z · bob-cli-vg.6.1.land--o] Integrated validation and deployment evidence for the reference-side gestures phase: bob-plugins gates passed (npm test, npm run validate, npm run docs:check; docs tests 449 passed, 1 skipped because font-generation dependencies are absent). Athena real-Obsidian acceptance on committed source 4c8c38a50fe038d9dc2531e9843cacf9b6de0f4f returned GO with 10/10 checks and every required scope assertion passing. The report and both 1400x1000 screenshots were copied into the primary workspace, their SHA-256 hashes matched Athena, and each screenshot was visually reviewed. Artifact refs: report file:explicit:0bbfee99b39ae3f0aba98020; task-owned image file:explicit:ffdc27c991ced35e6a9bdee9; frontmatter-owned image file:explicit:6dde190b64c1b611429c3b41. Deployment ran exactly `bob plugins sync --repo /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_99/sase/repos/linked/bob-plugins --no-pull` without force and exited 0 (1 copied, 0 skipped, 33 unchanged). Post-sync `bob plugins list` verified 12 synced, 0 drift, 0 not installed; bob-ledger-tools 1.187.18, bob-navigation-hotkeys 2.113.1, and task-status-cycler 1.65.4 are enabled, stamped to the committed source SHA, and all manifest/main.js/styles.css hashes match the source. Sync also reported the existing unrelated bob-emoji tracked-files warning in vault Git. Epic-symbols for bob-cli-vg.6.1, bob-cli-vg.6, and bob-cli-vg returned no entries; no task beads were created. The linked plan plan:202612/ref_reparent_obsidian_gestures.md is complete through bob-cli-vg.6.1. bob-cli-vg.6.1 closed first; its close then closed the now-complete bob-cli-vg.6 phase. The root epic bob-cli-vg remains open for its land agent.

[2026-12-08T02:20:01Z · bob-cli-vg.land] FOLLOW-UP TRIAGE (bob-cli-vg.land): read every note on .1-.7, .6.1(.1-.3), .7.1(.1-.2). Outcomes:
(1) .1 #1 docs-check over-budget bob-ledger-tools.md: DECLINED, no longer reproduces (just docs-check passes on this tree).
(2) .2 #1 teach bob_ref skill reparent + specific birth parents: CREATED feature task bob-cli-vs (medium, ready, related link to bob-cli-vg.2); no duplicate in task search or 1-week sweep; no active epic owns it.
(3) .6.1.1 #1 / .6.1.3 #2 write-safety rename test: already +1 on bob-cli-vh by bob-cli-vg.6.1.land (pre-epic repro on 72a70271), still ready; no further action.
(4) .6.1.1 #2 / .6.1.3 #3 editor CPU perf: already +1 on bob-cli-um (now closed) with DISCOVERED ISSUE on bob-cli-s9.19.7; no further action.
(5) .6.1.2 #1 ScanContext compile break: DECLINED, fixed by f159d8e1.
(6) .6.1.2 #2 / .6.1.3 #1 real-Obsidian acceptance: DECLINED as task, it was epic work and the 6.1 landing ran it (athena 10/10 GO on bob-plugins 4c8c38a5).
(7) Plan-only items: glossary:reference-note touch-up, which the residence-rule phase never recorded: DECLINED, because the plan found that strand's claim still true and the new decision strand carries the write-time rule. Auto-demote into blocked projects: DECLINED, because it only matters if the parity refusal causes trouble and there is no evidence it has. Reading Board context-menu reparent: DECLINED, because a settled choice keeps the Reading Board read-only and no bead proposed it. Incident repair (bob ref reparent sase_blog_zettel_anchor_fold_triage sase_blog): Bryan's live-vault action, which agents do not run; v0.8.0 ships the command.

[2026-12-08T02:20:21Z · bob-cli-vg.land] VERIFIED: all 7 phases closed; child epics .6.1 (3 phases) and .7.1 (2 phases) closed; every epic, phase, and child note reviewed. Decisions honored in source:
- archive_transplant: 4816230f reparent/archive.rs and reparent_archive tests.
- stamp_freshness: stamp_fresh in reparent/plan.rs.
- batch_form: -P in reparent/cli.rs.
- memory_glossary_fixes: ref-card 1ee82527; ref-panel e4db0e78 and 532d6606.
- memory_reparent_record: the residence-rule phase never delivered it, so this lander authored decisions:reference-parent-is-projected-eagerly (plan framing; cites the research report, plan, and commits), ran sase memory init and just docs-gen (docs/develop/decisions.md).
Code spot checks: plan_task_move composes ref_residence::plan_residence_updates into MovePlan.ref_parents; reparent options -b -d -F -f -o -P -r; props_ref_reparent_v1 advertised; catalog ref-reparent row; parent_reverts on full and scoped scan JSON, human, and notify paths; capture-targets parent field. 4816230f carries feat(ref)! (the open archived-task refusal code changed); it already shipped in v0.8.0.
LANDER REPAIR: the epic's refReparent docs pushed bob-plugins docs/develop/plugin-apis.md from 7999 to 8713 words, over the 8000-word develop cap. Following the task-settle precedent, moved them verbatim to new docs/develop/ref-reparent.md (nav.yml and index entries; table row links there) and dropped one redundant version sentence. The page is now 7999 words. Docs-only change; bob plugins sync: 0 copied, 34 unchanged.
INTEGRATION: non-epic bob-cli commits since 3fb73444: 2d96ff35 albums; e2753506 scoped scan -p (keeps parent_reverts); 95e69689 lazy read-only parent candidates (capture-targets parent intact); f159d8e1 ScanContext fix; 011c2dc5 xlib isolation; 781fa172 v0.8.0, which ships the epic. None duplicates or conflicts with reparent. bob-plugins 4c8c38a5 and bob-mac-capture 03afdc5c equal the heads the child landings verified; no later drift.
GATES: just check passed (fmt, clippy, 51 test binaries with 0 failures, including lib 9179 and cli 4756). just docs-check passed. bob-plugins docs:check passed with zero lint warnings; docs:inventory:check and npm run validate passed.
FOLLOW-UPS: see the triage note. Created bob-cli-vs; bob-cli-vh and bob-cli-um were carried; other proposals were declined with reasons.
epic-symbols: none. Justfile has no symvision recipe.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vg.1](bob-cli-vg.1.md) | Shared residence rule in the Rust task-move engine | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-vg.2](bob-cli-vg.2.md) | The bob ref reparent command | ✓ closed | large | 2026-12-06 | 1 | 2 |
| [bob-cli-vg.3](bob-cli-vg.3.md) | bob-cli surfaces, diagnostics, and loud scan reverts | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-vg.4](bob-cli-vg.4.md) | Archive transplant for done/ reading tasks | ✓ closed | large | 2026-12-06 | 1 | 1 |
| [bob-cli-vg.5](bob-cli-vg.5.md) | JavaScript twin of the residence rule behind Ctrl+Shift+M | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-vg.6](bob-cli-vg.6.md) | Reference-side gestures in Obsidian | ✓ closed | large | 2026-12-06 | 1 | 0 |
| [bob-cli-vg.7](bob-cli-vg.7.md) | Change Parent card in Bob Mac Capture's Refs panel | ✓ closed | large | 2026-12-06 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vg: Reparent references through one shared residence rule [closed]"]
    n1["bob-cli-vg.1: Shared residence rule in the Rust task-move engine [closed]"]
    n2["bob-cli-vg.2: The bob ref reparent command [closed]"]
    n3["bob-cli-vg.3: bob-cli surfaces, diagnostics, and loud scan reverts [closed]"]
    n4["bob-cli-vg.4: Archive transplant for done/ reading tasks [closed]"]
    n5["bob-cli-vg.5: JavaScript twin of the residence rule behind Ctrl+Shift+M [closed]"]
    n6["bob-cli-vg.6: Reference-side gestures in Obsidian [closed]"]
    n7["bob-cli-vg.6.1: Reference-side reparent gestures in Obsidian [closed]"]
    n8["bob-cli-vg.6.1.1: Reference reparent service and residence picker model [closed]"]
    n9["bob-cli-vg.6.1.2: Shared reference home picker and hotkey/card routing [closed]"]
    n10["bob-cli-vg.6.1.3: Guarded YAML parent offer and final reference contract [closed]"]
    n11["bob-cli-vg.7: Change Parent card in Bob Mac Capture's Refs panel [closed]"]
    n12["bob-cli-vg.7.1: Change Parent in Bob Refs [closed]"]
    n13["bob-cli-vg.7.1.1: Reparent protocol, destination ranking, and card state [closed]"]
    n14["bob-cli-vg.7.1.2: Wire Change Parent into Bob Refs and verify it on macOS [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n6 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n0 --> n11
    n11 --> n12
    n12 --> n13
    n12 --> n14
    n1 -.-> n2
    n1 -.-> n5
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n6
    n3 -.-> n11
    n5 -.-> n6
    n8 -.-> n9
    n9 -.-> n10
    n13 -.-> n14
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.1/README.md) | [bob-cli-vg.1](bob-cli-vg.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.2.md) | [bob-cli-vg.2](bob-cli-vg.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-vg.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.3.md) | [bob-cli-vg.3](bob-cli-vg.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.4.md) | [bob-cli-vg.4](bob-cli-vg.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.5/README.md) | [bob-cli-vg.5](bob-cli-vg.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.md) | [bob-cli-vg.6](bob-cli-vg.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-vg.6.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.1/README.md) | [bob-cli-vg.6.1.1](bob-cli-vg.6.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.6.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.2/README.md) | [bob-cli-vg.6.1.2](bob-cli-vg.6.1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.6.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.3/README.md) | [bob-cli-vg.6.1.3](bob-cli-vg.6.1.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-vg.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md) | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 22 |
| [bbugyi200.apollo.bob-cli-vg.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.md) | [bob-cli-vg.7](bob-cli-vg.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-vg.7.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.1.md) | [bob-cli-vg.7.1.1](bob-cli-vg.7.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.7.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.2.md) | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-vg.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.land.md) | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 11 |
| [bbugyi200.apollo.bob-cli-vg.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.land/README.md) | [bob-cli-vg](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3fb7344`](https://github.com/bobs-org/bob-cli/commit/3fb73444ffa1487316878d8513247c214aca216b) | feat(task-move): moved reading tasks drag their reference note along | [bob-cli-vg.1](bob-cli-vg.1.md) | 2026-12-06 23:20:16 EST |
| bob-plugins | [`bob-plugins@610d7fe`](https://github.com/bobs-org/bob-plugins/commit/610d7fe1fc5e0ae20386032cc500a310e0fc482f) | feat(navigation): keep reference parents aligned on task moves | [bob-cli-vg.5](bob-cli-vg.5.md) | 2026-12-06 23:54:44 EST |
| bob-cli | [`54e5f56`](https://github.com/bobs-org/bob-cli/commit/54e5f56fd93e2ec9cf40921188327c2083cbe5e4) | feat(ref): add safe reference reparent command | [bob-cli-vg.2](bob-cli-vg.2.md) | 2026-12-07 01:14:38 EST |
| bob-cli | [`1300db2`](https://github.com/bobs-org/bob-cli/commit/1300db265884d90c7d564972613cecb684c3ead5) | fix(ref): satisfy reparent check gate | [bob-cli-vg.2](bob-cli-vg.2.md) | 2026-12-07 02:03:54 EST |
| bob-cli | [`4816230`](https://github.com/bobs-org/bob-cli/commit/4816230f2f06bbf469b5289e97860d5ea19dc855) | feat(ref)!: transplant closed archived reading tasks on reparent | [bob-cli-vg.4](bob-cli-vg.4.md) | 2026-12-07 03:06:17 EST |
| bob-cli | [`e0af090`](https://github.com/bobs-org/bob-cli/commit/e0af090414e314adfd24b187bdf766e06b3152ad) | feat(ref): surface reparent on scan, catalog, props, and capture-targets | [bob-cli-vg.3](bob-cli-vg.3.md) | 2026-12-07 03:31:38 EST |
| bob-plugins | [`bob-plugins@2138f15`](https://github.com/bobs-org/bob-plugins/commit/2138f159592765a4c12e148e62e21170bfabd2b9) | feat(ledger-tools): add api.refReparent reference reparent service | [bob-cli-vg.6.1.1](bob-cli-vg.6.1.1.md) | 2026-12-07 06:31:26 EST |
| bob-mac-capture | [`bob-mac-capture@5408dc5`](https://github.com/bobs-org/bob-mac-capture/commit/5408dc511d7de225338c1711823b026e7a581655) | feat(refs): add Change Parent reparent contracts, ranking, and card state | [bob-cli-vg.7.1.1](bob-cli-vg.7.1.1.md) | 2026-12-07 06:48:42 EST |
| bob-plugins | [`bob-plugins@630aa88`](https://github.com/bobs-org/bob-plugins/commit/630aa882514ae23b900d5f0d21a530c9efe71ce1) | feat(reference): shared home picker for reference reparent gestures (reparent-surfaces) | [bob-cli-vg.6.1.2](bob-cli-vg.6.1.2.md) | 2026-12-07 07:26:14 EST |
| bob-cli | [`1ee8252`](https://github.com/bobs-org/bob-cli/commit/1ee82527f73c3235992d8fbf59da26fe20875c0e) | docs(memory): route Ref Card residence through bob ref reparent | [bob-cli-vg.6.1.3](bob-cli-vg.6.1.3.md) | 2026-12-07 08:19:18 EST |
| bob-plugins | [`bob-plugins@6c104d4`](https://github.com/bobs-org/bob-plugins/commit/6c104d4096624bb5e018bfa22d83c5934ab36aaa) | feat(ref): offer YAML parent reparent after props Source | [bob-cli-vg.6.1.3](bob-cli-vg.6.1.3.md) | 2026-12-07 08:20:06 EST |
| bob-plugins | [`bob-plugins@e1cd8c2`](https://github.com/bobs-org/bob-plugins/commit/e1cd8c297ae61a2f693f70ff4e687692804f8a53) | feat(ref): finish safe reparent gesture guards and acceptance harness | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 09:31:29 EST |
| bob-cli | [`e4db0e7`](https://github.com/bobs-org/bob-cli/commit/e4db0e78a861d8cf8738d09aa707d6c515894140) | docs(glossary): mention Change Parent card in ref panel | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 2026-12-07 10:01:00 EST |
| bob-mac-capture | [`bob-mac-capture@89511f5`](https://github.com/bobs-org/bob-mac-capture/commit/89511f58851c337fa9376b307f94aea8713deeb8) | feat(mac-capture): wire Change Parent card and show detailed move-back footer | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 2026-12-07 10:02:00 EST |
| bob-plugins | [`bob-plugins@2293a17`](https://github.com/bobs-org/bob-plugins/commit/2293a177e1f1f738e3b70b8df3af2c8af80b00ff) | refactor(ledger-tools): split reparent picker path helpers under the fragment limit | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 10:10:53 EST |
| bob-plugins | [`bob-plugins@48c26af`](https://github.com/bobs-org/bob-plugins/commit/48c26af1b5347927c5f3d677d0c96852e398f8bf) | feat(ref-reparent): repair refresh and acceptance coverage | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 10:42:57 EST |
| bob-cli | [`532d660`](https://github.com/bobs-org/bob-cli/commit/532d660633bed46e089d1bec68f618d12814078d) | docs(refs): regenerate Change Parent glossary entry | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 10:44:12 EST |
| bob-plugins | [`bob-plugins@d48e1db`](https://github.com/bobs-org/bob-plugins/commit/d48e1db1e29c6de2b4687fe926d6939370671f41) | fix(ref-reparent): repair refresh hook and acceptance checks | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 10:53:04 EST |
| bob-plugins | [`bob-plugins@968ebec`](https://github.com/bobs-org/bob-plugins/commit/968ebec250c0898209de2bebd7c4046b17f79e9b) | test(property-editor): await async stale excursion cleanup | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 11:19:14 EST |
| bob-mac-capture | [`bob-mac-capture@57c9e88`](https://github.com/bobs-org/bob-mac-capture/commit/57c9e8867a157eac6c52d8c8fbc84601ca68a763) | fix(mac-capture): keep Change Parent writes across hide and scan | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 11:50:08 EST |
| bob-plugins | [`bob-plugins@65f79be`](https://github.com/bobs-org/bob-plugins/commit/65f79beeed01248a24760a30c19d1e0cd78acd05) | fix(ref-reparent): align preview checks and use current Obsidian API | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 12:32:04 EST |
| bob-mac-capture | [`bob-mac-capture@f628ba5`](https://github.com/bobs-org/bob-mac-capture/commit/f628ba563d41b880104297def8a97b8ba767e918) | fix(mac-capture): admit Change Parent writes before scan queue | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 12:37:54 EST |
| bob-mac-capture | [`bob-mac-capture@9effd5e`](https://github.com/bobs-org/bob-mac-capture/commit/9effd5ea0974b1137d8da7c4259ee24220fcaebf) | fix(mac-capture): drain Change Parent previews on MainActor | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 13:32:25 EST |
| bob-plugins | [`bob-plugins@01cdd10`](https://github.com/bobs-org/bob-plugins/commit/01cdd10fe4d7da91cac0a86a6c6d49af39e5d29a) | fix(ref-reparent): initialize offer lifecycle and repair acceptance evidence | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 13:50:40 EST |
| bob-plugins | [`bob-plugins@042e068`](https://github.com/bobs-org/bob-plugins/commit/042e06898f10f968a553474eb09d47580519a49e) | fix(refs): refresh open panes after reparent | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 14:30:44 EST |
| bob-mac-capture | [`bob-mac-capture@d7aa74a`](https://github.com/bobs-org/bob-mac-capture/commit/d7aa74a6ebdef1fc06b0b2c1cdf4788c1cd1416a) | fix(mac-capture): keep Change Parent preview handle by Task identity | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 14:43:47 EST |
| bob-plugins | [`bob-plugins@995a53a`](https://github.com/bobs-org/bob-plugins/commit/995a53aa95a2c10dde029d9b3838cc98ea9fe680) | test(acceptance): repair reparent harness setup | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 15:00:40 EST |
| bob-plugins | [`bob-plugins@265ca30`](https://github.com/bobs-org/bob-plugins/commit/265ca30e48071fa17fd2420e86ef25696d2fe651) | test(acceptance): repair reparent harness observations | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 15:30:45 EST |
| bob-plugins | [`bob-plugins@4a3f84c`](https://github.com/bobs-org/bob-plugins/commit/4a3f84c42cb866994cb4e81dd2453f744c157370) | test(acceptance): place managed ref embed in designated slot | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 15:55:25 EST |
| bob-mac-capture | [`bob-mac-capture@7e61258`](https://github.com/bobs-org/bob-mac-capture/commit/7e612584ab63889ed96f824626304bb644e46ddc) | fix(mac-capture): detach Change Parent preview worker from MainActor | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 16:03:08 EST |
| bob-plugins | [`bob-plugins@9ee6bf6`](https://github.com/bobs-org/bob-plugins/commit/9ee6bf6cb3b5d6b3b3710d24e03dc932bdc17670) | test(acceptance): activate property rows before routing | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 16:15:02 EST |
| bob-plugins | [`bob-plugins@35988fa`](https://github.com/bobs-org/bob-plugins/commit/35988fa2adec55c98ab988a61ca81d9064ae4d4e) | test(acceptance): choose an eligible residence in picker flow | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 16:31:05 EST |
| bob-mac-capture | [`bob-mac-capture@1deffac`](https://github.com/bobs-org/bob-mac-capture/commit/1deffac60fd6b044ab6429213680c0df6cbe01c2) | fix(mac-capture): hop Change Parent preview handle on the main queue | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 16:52:28 EST |
| bob-plugins | [`bob-plugins@c2929de`](https://github.com/bobs-org/bob-plugins/commit/c2929de78aa7ea0ab5c3220639683f3b8e1e0820) | test(refs): align reparent acceptance with rename handoff | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 16:53:44 EST |
| bob-plugins | [`bob-plugins@78fd4a0`](https://github.com/bobs-org/bob-plugins/commit/78fd4a065ca9aef3da18fd8b4910623c2813c5f9) | test(refs): correct reparent acceptance assertions | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 17:19:22 EST |
| bob-mac-capture | [`bob-mac-capture@0c7bbcd`](https://github.com/bobs-org/bob-mac-capture/commit/0c7bbcd98ee5ec3dec6b14f42476ae4a39c58104) | fix(mac-capture): lock Change Parent preview worker retirement | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 17:33:07 EST |
| bob-plugins | [`bob-plugins@468c5b5`](https://github.com/bobs-org/bob-plugins/commit/468c5b5248acca0295e09d18514c05aa7d0e7f3d) | test(refs): isolate YAML acceptance flow lifecycle | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 17:42:54 EST |
| bob-plugins | [`bob-plugins@edaa546`](https://github.com/bobs-org/bob-plugins/commit/edaa54652ce89dab6c1c93a32f0164c4e8ced146) | test(refs): return scalar modal state in acceptance flow | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 18:01:53 EST |
| bob-mac-capture | [`bob-mac-capture@7110b90`](https://github.com/bobs-org/bob-mac-capture/commit/7110b9031a3004d9b833b93133d88a33a171a4be) | fix(mac-capture): slot Change Parent preview worker ownership | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 18:22:31 EST |
| bob-plugins | [`bob-plugins@09c48c7`](https://github.com/bobs-org/bob-plugins/commit/09c48c7698ba6026970d3268595fde18e923e15e) | fix(refs): refuse reparent with conflicting open panes | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 18:54:38 EST |
| bob-plugins | [`bob-plugins@01a9174`](https://github.com/bobs-org/bob-plugins/commit/01a917470c7107a23800f82fa4a1c0266d6caf28) | test(refs): verify open pane conflicts through picker creation | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 19:17:07 EST |
| bob-mac-capture | [`bob-mac-capture@03afdc5`](https://github.com/bobs-org/bob-mac-capture/commit/03afdc5c598cd3a10030e8d03a1ceacfb0cc8b2a) | fix(mac-capture): keep analysis loop ownership across clear-and-retype | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 19:20:56 EST |
| bob-plugins | [`bob-plugins@0b59353`](https://github.com/bobs-org/bob-plugins/commit/0b59353662e908dd9dab8dca58b5daebda9dc388) | fix(refs): scope q dismissal to reparent panels | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 19:41:10 EST |
| bob-cli--plans | [`bob-cli--plans@b782e21`](https://github.com/bobs-org/bob-cli--plans/commit/b782e21da4c691aa45b418dfcc8080febbc1be7f) | docs(plan): mark Change Parent in Bob Refs done | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 19:56:03 EST |
| bob-plugins | [`bob-plugins@4c8c38a`](https://github.com/bobs-org/bob-plugins/commit/4c8c38a50fe038d9dc2531e9843cacf9b6de0f4f) | test(refs): preserve divergent pane acceptance setup | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 20:06:20 EST |
| bob-cli | [`0b6c3ad`](https://github.com/bobs-org/bob-cli/commit/0b6c3ade22e92f9a3b93cb2671d6211b999a26df) | test(refs): retain Athena reference reparent acceptance evidence | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 20:37:10 EST |
| bob-cli | [`8dc7275`](https://github.com/bobs-org/bob-cli/commit/8dc7275e7d7848b87c67f53dddb14fcda54e59fa) | docs(memory): record eager reference parent projection decision | [bob-cli-vg](README.md) | 2026-12-07 21:21:44 EST |
| bob-plugins | [`bob-plugins@8075e73`](https://github.com/bobs-org/bob-plugins/commit/8075e7388bdeaec85d221ff5903499082a490966) | docs(develop): move reference reparent API to its own page | [bob-cli-vg](README.md) | 2026-12-07 21:22:28 EST |
| bob-cli--plans | [`bob-cli--plans@b2bf470`](https://github.com/bobs-org/bob-cli--plans/commit/b2bf4708a98c49b77d5a8c4e56a0a5fd9d172933) | chore(plans): mark ref\_reparent\_residence\_rule done | [bob-cli-vg](README.md) | 2026-12-07 21:23:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.5][1] | Need phase and epic notes to check prior work and understand assigned remainder | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--m][2] | Check legend state and unresolved symbols | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--o][2] | Confirm the root epic remains open after recording the completed child evidence | 3 |
| read-by | [agent:bob-cli-vg.7.1.land--c][3] | Confirm parent epic remains open and is not closed by this land | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.land.md

<!-- sase:referenced-by:end -->
