# Bead: bob-cli-fs — Starts-after relations offer the next task when one is parked or done

[Bead Pages](../README.md) / bob-cli-fs

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.5m.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.5m.linker.w0.md) · **Assignee:** `bob-cli-fs.land`
**Created:** 2026-11-02 05:57:11 EST · **Closed:** 2026-11-03 00:42:21 EST
**Plan:** [202611/starts\_after\_relation.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/starts_after_relation.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/starts_after_relation.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/starts_after_relation.md

<!-- sase:links:end -->

## Description

A task linked "S starts after T" is offered as a successor (never auto-linked, never blocked) when T is parked (left Pending with no live Task Link today) or done, on every surface, and every surface says plainly which relation and which event fired.

## Notes

[2026-11-02T14:02:41Z · bob-cli-fs.2.1.land] DISCOVERED ISSUE: Landing bob-cli-fs.2.1 verified phase bob-cli-fs.2.1.1 PROPOSED FOLLOW-UP notes #1/#2. At bob-cli cb729a76 and bob-plugins 5f1c23c, cycler relation_successor/vectors.json is byte-identical to bob-cli (SHA256 08ffccedd68489dbfc06c73faf7a1be65df7b49cb48fdee1804f98d748c11cc0), but navigation fixtures still have invalid unquoted SA23 YAML and the 49-character SU-P22 expectation. Navigation src/206b-successor-relation-copy.js also slices 48 UTF-16 code units then appends ellipsis, violating the approved 48-character-inclusive Unicode-safe cap. This is outstanding integration caused by the shared fixture correction, not a new task; the bob-cli-fs.2.1 landing repair tale will sync the navigation fixture and repair/verify its truncation. No changes to other parent phases are requested.

[2026-11-02T18:15:19Z · bob-cli-fl.land] DISCOVERED ISSUE (from bob-cli-fl land agent, 2026-11-02): just check fails on master d8b4d4fb in docs_reference::cli_reference_is_current — docs/reference/cli/capture-complete.md, capture-parse.md, and relations.md are out of date. BOB_UPDATE_GOLDENS=1 cargo test --test cli docs_reference regenerates one line in each: 'Configured cancel and complete labels' becomes 'Configured cancel, complete, and successor labels', adding offers_source / relation_successor wording. That is the help text added by d8b4d4fb feat(relations): surface successor label effects (SASE_BEAD bob-cli-fs.3). Fix: run just docs-gen and commit the three regenerated reference pages. bob-cli-fl did not change them, to avoid colliding with this epic's landing.

[2026-11-03T02:56:19Z · bob-cli-g9.land] DISCOVERED ISSUE (from bob-cli-g9.land, proposed by bob-cli-g9.5 note #1): at bob-cli beae4dc7 and bob-plugins 8275198, both plugin copies of relation_successor/vectors.json (plugins/task-status-cycler/scripts/fixtures and plugins/bob-navigation-hotkeys/scripts/fixtures) differ from bob-cli tests/fixtures/relation_successor/vectors.json (first diff at byte 20618, line 101). bob-cli 71907dab (SASE_BEAD bob-cli-fs.5, capture unlink hand-offs v1.1) moved SA31/SA32 to non-UI capture unlink, and the plugins still carry them as v1.1 UI cases. The cycler vectors test fails identically on clean base trees. Fix: re-sync both plugin fixture copies byte-for-byte from bob-cli and adjust the plugin vector runners if SA31/SA32 now belong to capture only.

[2026-11-03T03:56:31Z · bob-cli-fs.land] LAND AUDIT + FOLLOW-UP TRIAGE (bob-cli-fs.land, bob-cli a414c171 / bob-plugins 2f172a2). Reviewed the epic, all 11 phases, nested epics fs.2.1/fs.4.1/fs.8.1/fs.10.1 and their 17 phases with every note, plan DECISIONS (glossary-only memory edits honored; no decisions edit), source (relations.successor_labels policy, inverse.rs starts after->starts before, relation_sources.rs, task_toggle.rs unlink parked event, docs task-relations §20 / task-dependencies §12.7/§12.18/§12.19), and post-start drift in bob-cli (62 commits since 0095426d: clock/gcal/freshness/decay/merged-Pomodoro/lineup) and bob-plugins (decay ladder, clock inheritance, 1f2c1f8 successor targeting): none conflicts with or needs relation wiring (decay step-down and reconcile settles are silent per plan Events). Scratch-vault smokes with a release build: x* raises event parked and ! raises event done with Starts after group; relations off gives no group. FOLLOW-UP TRIAGE: fs.6 #1, fs.7 #1, fs.9 #1 (pre-existing bob-plugins npm failures) are duplicates of open bob-cli-et/f7/eh/ff/f8, already corroborated from this epic lineage by bob-cli-fs.8.1.land; no causal in-progress epic; declined, no new task, no repeat +1 without new independent evidence. Grandchild proposals (fs.2.1.1 x2, fs.2.1.3, fs.8.1.4 x3) were dispositioned by their landers (resolved by e9f2fb7 / b483c93b, duplicates of et/f7/eh/ff/f8). Epic note #2 (stale CLI reference pages) resolved by 8c140e43. REMAINING EPIC WORK (caused by this epic): (1) epic note #3 confirmed: both plugin relation_successor/vectors.json copies (sha 08ffcced) differ from bob-cli (b992209a) only in ui_only/coverage for SA31/SA32 after 71907dab; cycler byte-identity test fails. (2) relation-enabled capture overhead is unowned (bob-cli-gc excludes it): athena same-binary on/off medians x* 58->98 ms (+40, crosses the 70 ms budget that the off path meets), ! 75->96 (+21 with equal CPU despite the shared byte pass), zero-source ! 58->86 (+28 vs +17 for the dependents pass). Planning one medium tale for both plus closeout. epic-symbols: none.

[2026-11-03T03:58:43Z · bob-cli-fs.land] Planned the remaining epic work as medium tale sase_plan_starts_after_landing.md: (1) byte re-sync of both bob-plugins relation_successor/vectors.json copies (cycler byte-identity test currently 21/22); (2) attribute and cut relation-enabled capture overhead on the x* / ! paths, targeting on-off deltas measured on athena (! shared pass <= +5 ms; relation-only x* and zero-source ! <= dependents-pass cost + 5 ms) and a re-measure recorded in task-dependencies §12.7 for athena and apollo; (3) same-turn closeout: epic-symbols (none at audit), normal close with verification note, symvision (no recipe at audit), plan status done. No parent_bead.

[2026-11-03T05:42:21Z · bob-cli-fs.land--5] Land close for bob-cli-fs after tale plan:202611/starts_after_landing.md.

LAND AUDIT: All 11 phases and nested epics fs.2.1/fs.4.1/fs.8.1/fs.10.1 verified; DECISIONS honored (glossary-only memory; no decision-record edits); source and docs verified; post-start drift in bob-cli and bob-plugins needed no relation wiring. See epic note #4.

FOLLOW-UP TRIAGE: fs.6 #1, fs.7 #1, and fs.9 #1 declined as duplicates of open bob-cli-et/f7/eh/ff/f8, already corroborated by bob-cli-fs.8.1.land; grandchild proposals dispositioned by their landers; epic note #2 resolved by 8c140e43.

FIXTURE RE-SYNC: bob-plugins dc319a7c test(relation-successors): re-sync vectors after capture unlink moved SA31/SA32. Three matching sha256 b992209735ba4bf882d17eb0f2657d7e420ed6523515f72cee0d209a63b08c31 (bob-cli tests/fixtures/relation_successor/vectors.json and both plugin copies). `bob plugins sync` from the opened checkout refused to overwrite vault-deployed bob-ledger-tools without -F; did not force; fixtures are not deployed.

OVERHEAD FIX: Temporary Instant timers (removed before commit) attributed remaining cost to vault-wide LINKS retention, full overlay as dependency_notes, FileScan clone / NoteIndex rebuild, and effective_relation_state_map over all notes. Three serial-path fixes: event-token prefilter + proof-only dep notes; MapTargetReader borrows FileScan and classify reuses NoteIndex; effective_relation_state_map restricted to source_texts paths. Athena same-binary on−off after (candidate sha256 ab7eccb1a9ee25de1d58f884207af980d5fbbad8d5eb40803a0b19e95fe4e6bc, master e324dd2fcdc359e1b7f379c39b315a94f03c2201c711517c00602309590e5c09, source-tree diff sha256 e0baf0b5571e568f95c12f847874023bb239a12d5b19721623c7365b14b6a43a): hello −0.18, x +0.15, x* +22.05, !noid +13.99, !implement +6.10; D=16.58. A missed by 1.1 ms (leftover SuccessorTypeRouting::load for the offer, plus ~1 ms overlay); B met (+13.99 ≤ 21.58); C missed by 0.47 ms (byte pass ~13 ms plus ~2 ms routing). Stretch x* on 77.83 vs ≤70; relations off already meets (55.78). Apollo master vs candidate (relations on, 25 interleaved after 5 warmups): x* −40.95, !noid −31.83, !implement −29.26, !+deps −57.59; still miss ≤70 ms because the pre-feature ! path is already over that budget (bob-cli-gc). hello/x unchanged.

GATES: just fmt pass; cargo test --lib task_complete:: 195 pass; cargo test --lib capture::relation_sources 13 pass (added unreadable LINKS-without-^id taint pin); just docs-check pass; just check exit 0 (ade5zdrxf7b2, 6m 30s) including capture::relation_presentation::unavailable_prints_uncertainty_and_omits_groups; hz3pkj56z0q7 was an sccache abort, not a test miss. Final smokes on that candidate: on x* parked + Starts after “Send implementation prompt”; on !implement done + Starts after; off x* no group. just symvision: no recipe in this Justfile. epic-symbols: none. SA27: event-token retention no longer skips unreadable LINKS notes; they still make relation_check unavailable.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-fs.1](bob-cli-fs.1.md) | Contract, shared vectors, inverse pair, and glossary | ✓ closed | medium | 2026-11-02 | 1 | 1 |
| [bob-cli-fs.10](bob-cli-fs.10.md) | Bob Mac Capture generic group copy and relation presentation | ✓ closed | large | 2026-11-02 | 0 | 0 |
| [bob-cli-fs.11](bob-cli-fs.11.md) | Enable starts after in chezmoi and smoke it | ✓ closed | small | 2026-11-02 | 1 | 1 |
| [bob-cli-fs.2](bob-cli-fs.2.md) | Rust policy and relation-successor engine | ✓ closed | large | 2026-11-02 | 0 | 0 |
| [bob-cli-fs.3](bob-cli-fs.3.md) | Rust authoring indications and relations list | ✓ closed | medium | 2026-11-02 | 1 | 1 |
| [bob-cli-fs.4](bob-cli-fs.4.md) | Capture events, snapshot, reporting, and bob-authored group copy | ✓ closed | large | 2026-11-02 | 0 | 0 |
| [bob-cli-fs.5](bob-cli-fs.5.md) | Capture unlink hand-offs (v1.1) | ✓ closed | medium | 2026-11-02 | 1 | 1 |
| [bob-cli-fs.6](bob-cli-fs.6.md) | Obsidian picker v3 and notice v3 presentation | ✓ closed | medium | 2026-11-02 | 1 | 1 |
| [bob-cli-fs.7](bob-cli-fs.7.md) | Obsidian inverse pair and relation-stage indications | ✓ closed | medium | 2026-11-02 | 1 | 1 |
| [bob-cli-fs.8](bob-cli-fs.8.md) | Obsidian cycler relation-successor engine (Done path) | ✓ closed | large | 2026-11-02 | 0 | 0 |
| [bob-cli-fs.9](bob-cli-fs.9.md) | Obsidian unlink hand-offs (v1.1) | ✓ closed | medium | 2026-11-02 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fs: Starts-after relations offer the next task when one is parked or done [closed]"]
    n1["bob-cli-fs.1: Contract, shared vectors, inverse pair, and glossary [closed]"]
    n2["bob-cli-fs.10: Bob Mac Capture generic group copy and relation presentation [closed]"]
    n3["bob-cli-fs.10.1: Bob Mac Capture relation successors [closed]"]
    n4["bob-cli-fs.10.1.1: Decode relation successors and generate real-Bob fixtures [closed]"]
    n5["bob-cli-fs.10.1.2: Render Bob-authored Pull-In groups and select relation offers [closed]"]
    n6["bob-cli-fs.10.1.3: Present relation previews, held notices, notifications, and badges [closed]"]
    n7["bob-cli-fs.10.1.4: Show relation offer authoring cues and finish the Mac contract docs [closed]"]
    n8["bob-cli-fs.11: Enable starts after in chezmoi and smoke it [closed]"]
    n9["bob-cli-fs.2: Rust policy and relation-successor engine [closed]"]
    n10["bob-cli-fs.2.1: Rust relation-successor policy and planner for bob-cli-fs.2 [closed]"]
    n11["bob-cli-fs.2.1.1: Successor-label policy and shared copy [closed]"]
    n12["bob-cli-fs.2.1.2: Pure relation extraction and classification [closed]"]
    n13["bob-cli-fs.2.1.3: Merge relation offers into successor planning [closed]"]
    n14["bob-cli-fs.3: Rust authoring indications and relations list [closed]"]
    n15["bob-cli-fs.4: Capture events, snapshot, reporting, and bob-authored group copy [closed]"]
    n16["bob-cli-fs.4.1: Finish capture relation successors for bob-cli-fs.4 [closed]"]
    n17["bob-cli-fs.4.1.1: Share lazy dependency and relation source reads [closed]"]
    n18["bob-cli-fs.4.1.2: Wire managed Done events and relation JSON [closed]"]
    n19["bob-cli-fs.4.1.3: Wire Pomodoro parked and Done events [closed]"]
    n20["bob-cli-fs.4.1.4: Net relation offers across capture items [closed]"]
    n21["bob-cli-fs.4.1.5: Author generic pull-in copy and relation human output [closed]"]
    n22["bob-cli-fs.4.1.6: Complete conformance and measure Apollo budgets [closed]"]
    n23["bob-cli-fs.5: Capture unlink hand-offs (v1.1) [closed]"]
    n24["bob-cli-fs.6: Obsidian picker v3 and notice v3 presentation [closed]"]
    n25["bob-cli-fs.7: Obsidian inverse pair and relation-stage indications [closed]"]
    n26["bob-cli-fs.8: Obsidian cycler relation-successor engine (Done path) [closed]"]
    n27["bob-cli-fs.8.1: Obsidian cycler relation successors on managed Done [closed]"]
    n28["bob-cli-fs.8.1.1: Relation policy, pure rule, and shared copy [closed]"]
    n29["bob-cli-fs.8.1.2: Integrate relation offers with recovery and selection [closed]"]
    n30["bob-cli-fs.8.1.3: Wire managed Done with fresh relation reads and receipts [closed]"]
    n31["bob-cli-fs.8.1.4: Document, validate, and deploy the cycler [closed]"]
    n32["bob-cli-fs.9: Obsidian unlink hand-offs (v1.1) [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n3 --> n7
    n0 --> n8
    n0 --> n9
    n9 --> n10
    n10 --> n11
    n10 --> n12
    n10 --> n13
    n0 --> n14
    n0 --> n15
    n15 --> n16
    n16 --> n17
    n16 --> n18
    n16 --> n19
    n16 --> n20
    n16 --> n21
    n16 --> n22
    n0 --> n23
    n0 --> n24
    n0 --> n25
    n0 --> n26
    n26 --> n27
    n27 --> n28
    n27 --> n29
    n27 --> n30
    n27 --> n31
    n0 --> n32
    n1 -.-> n9
    n1 -.-> n24
    n1 -.-> n25
    n1 -.-> n26
    n2 -.-> n8
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n9 -.-> n14
    n9 -.-> n15
    n11 -.-> n12
    n12 -.-> n13
    n14 -.-> n2
    n14 -.-> n8
    n15 -.-> n2
    n15 -.-> n8
    n15 -.-> n23
    n17 -.-> n18
    n18 -.-> n19
    n19 -.-> n20
    n20 -.-> n21
    n21 -.-> n22
    n23 -.-> n2
    n24 -.-> n26
    n25 -.-> n8
    n26 -.-> n8
    n26 -.-> n32
    n28 -.-> n29
    n29 -.-> n30
    n30 -.-> n31
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-fs.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.1.md) | [bob-cli-fs.1](bob-cli-fs.1.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.10.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.10.1.1.md) | [bob-cli-fs.10.1.1](bob-cli-fs.10.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.10.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.10.1.2/README.md) | [bob-cli-fs.10.1.2](bob-cli-fs.10.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.10.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.10.1.3/README.md) | [bob-cli-fs.10.1.3](bob-cli-fs.10.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.10.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.10.1.4.md) | [bob-cli-fs.10.1.4](bob-cli-fs.10.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.10.1.land.md) | [bob-cli-fs.10.1](bob-cli-fs.10.1.md) | 2 |
| [bbugyi200.athena.bob-cli-fs.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.11/README.md) | [bob-cli-fs.11](bob-cli-fs.11.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.2.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.2.1.1/README.md) | [bob-cli-fs.2.1.1](bob-cli-fs.2.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.2.1.2/README.md) | [bob-cli-fs.2.1.2](bob-cli-fs.2.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.2.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.2.1.3/README.md) | [bob-cli-fs.2.1.3](bob-cli-fs.2.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.2.1.land.md) | [bob-cli-fs.2.1](bob-cli-fs.2.1.md) | 4 |
| [bbugyi200.athena.bob-cli-fs.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.3.md) | [bob-cli-fs.3](bob-cli-fs.3.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.4.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.4.1.1.md) | [bob-cli-fs.4.1.1](bob-cli-fs.4.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.4.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.4.1.2.md) | [bob-cli-fs.4.1.2](bob-cli-fs.4.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.4.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.4.1.3/README.md) | [bob-cli-fs.4.1.3](bob-cli-fs.4.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.4.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.4.1.4/README.md) | [bob-cli-fs.4.1.4](bob-cli-fs.4.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.4.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.4.1.5/README.md) | [bob-cli-fs.4.1.5](bob-cli-fs.4.1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.4.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.4.1.6.md) | [bob-cli-fs.4.1.6](bob-cli-fs.4.1.6.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.4.1.land.md) | [bob-cli-fs.4.1](bob-cli-fs.4.1.md) | 2 |
| [bbugyi200.athena.bob-cli-fs.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.5.md) | [bob-cli-fs.5](bob-cli-fs.5.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.6/README.md) | [bob-cli-fs.6](bob-cli-fs.6.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.7/README.md) | [bob-cli-fs.7](bob-cli-fs.7.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.8.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.8.1.1/README.md) | [bob-cli-fs.8.1.1](bob-cli-fs.8.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.8.1.2/README.md) | [bob-cli-fs.8.1.2](bob-cli-fs.8.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.8.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.8.1.3.md) | [bob-cli-fs.8.1.3](bob-cli-fs.8.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.8.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.8.1.4/README.md) | [bob-cli-fs.8.1.4](bob-cli-fs.8.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.8.1.land/README.md) | [bob-cli-fs.8.1](bob-cli-fs.8.1.md) | 2 |
| [bbugyi200.athena.bob-cli-fs.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.9/README.md) | [bob-cli-fs.9](bob-cli-fs.9.md) | 1 |
| [bbugyi200.athena.bob-cli-fs.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.land.md) | [bob-cli-fs](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0095426`](https://github.com/bobs-org/bob-cli/commit/0095426daa386bd9ff3c1006f228e8a33548bf4e) | feat(task-relations): document successor offer contract | [bob-cli-fs.1](bob-cli-fs.1.md) | 2026-11-02 06:20:05 EST |
| bob-plugins | [`bob-plugins@a3e3462`](https://github.com/bobs-org/bob-plugins/commit/a3e346201fdb0acb0660dd4d263e74f7a080efd6) | feat(nav): show starts-after successor indications in relation stages | [bob-cli-fs.7](bob-cli-fs.7.md) | 2026-11-02 06:47:47 EST |
| bob-plugins | [`bob-plugins@7cc1735`](https://github.com/bobs-org/bob-plugins/commit/7cc17352985be3cb11cf1b6b81bc6cbf74fbb466) | feat(nav-hotkeys): present relation successor picker and notice v3 | [bob-cli-fs.6](bob-cli-fs.6.md) | 2026-11-02 06:55:11 EST |
| bob-cli | [`c3a2e62`](https://github.com/bobs-org/bob-cli/commit/c3a2e62acdec4ca22dc740038862ce5648156461) | feat(task-relations): add successor-label policy and shared copy | [bob-cli-fs.2.1.1](bob-cli-fs.2.1.1.md) | 2026-11-02 07:00:54 EST |
| bob-plugins | [`bob-plugins@4447723`](https://github.com/bobs-org/bob-plugins/commit/4447723dd13eeb09eab9f14f316c306780cafe4d) | feat(task-status-cycler): add relation successor policy, planner, and copy | [bob-cli-fs.8.1.1](bob-cli-fs.8.1.1.md) | 2026-11-02 07:34:01 EST |
| bob-cli | [`ace86f8`](https://github.com/bobs-org/bob-cli/commit/ace86f8e5d7fc9c2103e7513953548b119b6629c) | feat(task-relations): add pure relation-successor classifier | [bob-cli-fs.2.1.2](bob-cli-fs.2.1.2.md) | 2026-11-02 07:39:55 EST |
| bob-plugins | [`bob-plugins@65d25d9`](https://github.com/bobs-org/bob-plugins/commit/65d25d97660160059c4ec746bea9623938a36159) | feat(task-status-cycler): merge relation offers into successor pipeline | [bob-cli-fs.8.1.2](bob-cli-fs.8.1.2.md) | 2026-11-02 08:17:02 EST |
| bob-plugins | [`bob-plugins@f4550e2`](https://github.com/bobs-org/bob-plugins/commit/f4550e297077687c27c441ce8bafed878df3e921) | feat(task-status-cycler): wire relation successors on Done gestures | [bob-cli-fs.8.1.3](bob-cli-fs.8.1.3.md) | 2026-11-02 08:46:59 EST |
| bob-cli | [`cb729a7`](https://github.com/bobs-org/bob-cli/commit/cb729a76190d4c365ebd470e5dac8ee54e9f5705) | feat(task-relations): merge relation offers into successor planning | [bob-cli-fs.2.1.3](bob-cli-fs.2.1.3.md) | 2026-11-02 08:49:32 EST |
| bob-plugins | [`bob-plugins@2ead3a8`](https://github.com/bobs-org/bob-plugins/commit/2ead3a8d60202bb1c187ee5f5926bac37713e955) | feat(task-status-cycler): ship relation-successor docs as 1.46.0 | [bob-cli-fs.8.1.4](bob-cli-fs.8.1.4.md) | 2026-11-02 09:00:36 EST |
| bob-cli | [`98bfec6`](https://github.com/bobs-org/bob-cli/commit/98bfec6aca2a877b9bceccb2ce5c9dbd6aa39267) | feat(task-relations): repair relation-successor ordering, identity, and recovery regressions | [bob-cli-fs.2.1](bob-cli-fs.2.1.md) | 2026-11-02 09:28:30 EST |
| bob-plugins | [`bob-plugins@e9f2fb7`](https://github.com/bobs-org/bob-plugins/commit/e9f2fb71019fbaa4a78579339c0c4b995f681218) | fix(nav): sync relation-successor vectors and 48-scalar truncation parity | [bob-cli-fs.2.1](bob-cli-fs.2.1.md) | 2026-11-02 09:28:56 EST |
| bob-plugins | [`bob-plugins@4502b73`](https://github.com/bobs-org/bob-plugins/commit/4502b731bddda0cac9551bd594ffffc6c65fee43) | fix(task-status-cycler): repair relation-successor holds, recovery merge, and picker results | [bob-cli-fs.8.1](bob-cli-fs.8.1.md) | 2026-11-02 10:22:30 EST |
| bob-cli--plans | [`bob-cli--plans@e0da4ea`](https://github.com/bobs-org/bob-cli--plans/commit/e0da4ea604146f299ffabfeccfdf7339f5db9785) | chore(plans): mark cycler\_relation\_successors and its closeout done | [bob-cli-fs.8.1](bob-cli-fs.8.1.md) | 2026-11-02 10:22:51 EST |
| bob-plugins | [`bob-plugins@ffe1727`](https://github.com/bobs-org/bob-plugins/commit/ffe1727cc4393b687dc44ac4f2477795794a312b) | feat(task-status-cycler): offer parked successors when Unlink parks a Pending task | [bob-cli-fs.9](bob-cli-fs.9.md) | 2026-11-02 10:45:29 EST |
| bob-cli | [`fdc34de`](https://github.com/bobs-org/bob-cli/commit/fdc34de9bf82600e187ef8f6ebb66473fc4d2bbf) | fix(task-complete): finish relation successor core | [bob-cli-fs.2.1](bob-cli-fs.2.1.md) | 2026-11-02 12:17:57 EST |
| bob-cli--plans | [`bob-cli--plans@07e1151`](https://github.com/bobs-org/bob-cli--plans/commit/07e115192e515d4e1d6db2ab384869ca0ce89030) | docs(plans): mark relation successor core complete | [bob-cli-fs.2.1](bob-cli-fs.2.1.md) | 2026-11-02 12:18:27 EST |
| bob-cli | [`d8b4d4f`](https://github.com/bobs-org/bob-cli/commit/d8b4d4fbdc7b9ec4868798fb40cacb687a10ebaf) | feat(relations): surface successor label effects | [bob-cli-fs.3](bob-cli-fs.3.md) | 2026-11-02 12:49:04 EST |
| bob-cli | [`30ae6ac`](https://github.com/bobs-org/bob-cli/commit/30ae6ac9786b58eeb5086cd1c6fea9ce808d55fe) | feat(capture): share lazy relation source snapshots | [bob-cli-fs.4.1.1](bob-cli-fs.4.1.1.md) | 2026-11-02 13:16:29 EST |
| bob-cli | [`e013169`](https://github.com/bobs-org/bob-cli/commit/e01316937db67b83b5cb9f9824c99748b5043438) | feat(capture): offer relation successors on managed Done | [bob-cli-fs.4.1.2](bob-cli-fs.4.1.2.md) | 2026-11-02 14:29:08 EST |
| bob-cli | [`690f006`](https://github.com/bobs-org/bob-cli/commit/690f006a9ca85cb219b07f05c63f3d0f2644f02b) | feat(capture): plan parked successors on pomodoro close | [bob-cli-fs.4.1.3](bob-cli-fs.4.1.3.md) | 2026-11-02 15:00:11 EST |
| bob-cli | [`d9d070b`](https://github.com/bobs-org/bob-cli/commit/d9d070b7fc1bb51d254b45fd6954bddd47e40ce8) | feat(capture): net relation offers across capture items | [bob-cli-fs.4.1.4](bob-cli-fs.4.1.4.md) | 2026-11-02 15:28:37 EST |
| bob-cli | [`d53756f`](https://github.com/bobs-org/bob-cli/commit/d53756fdd5b33121191130c07a1715f9d7d481e4) | feat(capture): emit ordered pull-in groups and relation human copy | [bob-cli-fs.4.1.5](bob-cli-fs.4.1.5.md) | 2026-11-02 16:18:20 EST |
| bob-cli | [`c20263c`](https://github.com/bobs-org/bob-cli/commit/c20263c6f0f3b4f2a720641a1ae579c5c9b68489) | fix(capture): skip previous-daily relation sources by relative path | [bob-cli-fs.4.1.6](bob-cli-fs.4.1.6.md) | 2026-11-02 17:51:45 EST |
| bob-cli | [`2aec2aa`](https://github.com/bobs-org/bob-cli/commit/2aec2aa472cf90d22ce607d3805dbceb10c92f72) | perf(capture): trim relation-successor overhead and re-measure apollo budgets | [bob-cli-fs.4.1](bob-cli-fs.4.1.md) | 2026-11-02 18:58:22 EST |
| bob-cli--plans | [`bob-cli--plans@70854a9`](https://github.com/bobs-org/bob-cli--plans/commit/70854a952c73220929f83a89761d7a224526113e) | docs(plans): mark capture\_relation\_successors done | [bob-cli-fs.4.1](bob-cli-fs.4.1.md) | 2026-11-02 18:58:51 EST |
| bob-cli | [`71907da`](https://github.com/bobs-org/bob-cli/commit/71907dab7ceb7dab45a401a700e7069cd767bc24) | feat(capture): offer relation successors on Pending unlink | [bob-cli-fs.5](bob-cli-fs.5.md) | 2026-11-02 19:36:19 EST |
| bob-mac-capture | [`bob-mac-capture@4b8db34`](https://github.com/bobs-org/bob-mac-capture/commit/4b8db345ac93e9f8d20b944ffb3d2f4252235e6c) | feat(capture): decode relation successor payloads | [bob-cli-fs.10.1.1](bob-cli-fs.10.1.1.md) | 2026-11-02 20:16:46 EST |
| bob-mac-capture | [`bob-mac-capture@52a222a`](https://github.com/bobs-org/bob-mac-capture/commit/52a222ad38211eafaa6afae79a39597fd8d46687) | feat(capture): render Bob-authored Pull-In relation groups | [bob-cli-fs.10.1.2](bob-cli-fs.10.1.2.md) | 2026-11-02 20:37:04 EST |
| bob-mac-capture | [`bob-mac-capture@e3f0817`](https://github.com/bobs-org/bob-mac-capture/commit/e3f0817988b4fbca800a5b7014e59cc393fe5f66) | feat(capture): present relation previews, held notices, notifications, and badges | [bob-cli-fs.10.1.3](bob-cli-fs.10.1.3.md) | 2026-11-02 20:56:20 EST |
| bob-mac-capture | [`bob-mac-capture@5e95b8f`](https://github.com/bobs-org/bob-mac-capture/commit/5e95b8fe17daa65ee95eaf41fc391f1c80930abc) | feat(capture): show relation offer authoring cues | [bob-cli-fs.10.1.4](bob-cli-fs.10.1.4.md) | 2026-11-02 21:20:55 EST |
| bob-mac-capture | [`bob-mac-capture@17bd529`](https://github.com/bobs-org/bob-mac-capture/commit/17bd529a2d80c46be39bc18e99be0b101701eefa) | feat(capture): repair Mac relation presentation and finish nested landing | [bob-cli-fs.10.1](bob-cli-fs.10.1.md) | 2026-11-02 22:12:58 EST |
| bob-cli--plans | [`bob-cli--plans@69f84d1`](https://github.com/bobs-org/bob-cli--plans/commit/69f84d170984b4b1d426cea1d4510500015ca13f) | docs(plans): mark mac\_relation\_successors done | [bob-cli-fs.10.1](bob-cli-fs.10.1.md) | 2026-11-02 22:13:34 EST |
| chezmoi | [`chezmoi@5f4b332`](https://github.com/bbugyi200/dotfiles/commit/5f4b332686fa8f024b6b11b8231790d712e7cc8c) | feat(bob): enable starts after successor labels | [bob-cli-fs.11](bob-cli-fs.11.md) | 2026-11-02 22:29:14 EST |
| bob-plugins | [`bob-plugins@dc319a7`](https://github.com/bobs-org/bob-plugins/commit/dc319a7c4f525dd4768b92a73be7ed550548cff6) | test(relation-successors): re-sync vectors after capture unlink moved SA31/SA32 | [bob-cli-fs](README.md) | 2026-11-02 23:02:09 EST |
| bob-cli | [`65a12f0`](https://github.com/bobs-org/bob-cli/commit/65a12f0aa7694ffc04859de557ccee033a88d2e6) | perf(capture): narrow starts-after relation-source reads on capture close | [bob-cli-fs](README.md) | 2026-11-03 00:43:33 EST |
| bob-cli--plans | [`bob-cli--plans@ef4c489`](https://github.com/bobs-org/bob-cli--plans/commit/ef4c489fe9cbae015bae3d17cd37f0ac91f497f7) | docs(starts-after): mark epic plan done after bob-cli-fs land close | [bob-cli-fs](README.md) | 2026-11-03 00:44:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-fs.11][1] | epic scope and decisions | 1 |
| read-by | [agent:bob-cli-fs.land--5][2] | Need current epic status, descendants, and notes before land close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.land.md

<!-- sase:referenced-by:end -->
