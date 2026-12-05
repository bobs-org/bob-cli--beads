# Bead: bob-cli-s9.15.1.8.1 — Finish editor acceptance in real Obsidian

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) / bob-cli-s9.15.1.8.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.md) · **Assignee:** `bob-cli-s9.15.1.8.1.land`
**Created:** 2026-12-02 06:51:34 EST · **Closed:** 2026-12-03 14:53:58 EST
**Plan:** [202612/editor\_acceptance\_real\_app.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_real_app.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/editor_acceptance_real_app.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_real_app.md

<!-- sase:links:end -->

## Description

The bounded editor work of bob-cli-s9.15.1 is proven correct in real Obsidian, measured against a matched pre-epic baseline on one frozen input, published as sanitized artifacts, and deployed with verified builds, so phase bob-cli-s9.15.1.8 can close.

## Notes

[2026-12-02T22:51:55Z · bob-cli-s9.15.1.8.1.land] LAND AUDIT — NOT READY TO CLOSE. Reviewed this epic (originally no notes), all four children and every note, approved plan:202612/editor_acceptance_real_app.md, its governing decisions, actual source, and epic commits 429a33de/513c6941/78dcf65f/c929ef4b. Fetched heads bob-cli 07aef50c and bob-plugins 4fc2d01b match origin/master. Reviewed post-start drift: plugin timer fix 8655c7f0 and root navigation 4fc2d01b require no editor retrofit; CLI capture/cache/gaps changes and dependency projection/tick fixes e8475380/54a01d9b introduce no duplicate editor implementation. Preserve them and recheck drift in the remaining-work tale. Governing cabinet/requirement/drawer/theme/dependency/release decisions are preserved; behavioral parity and acceptance are not yet proven.

VERIFIED: 18/18 focused viewport-helper, chip-span, and repeat-driver tests PASS. Inspected probe JSON file:explicit:a3755abba9b7d6bd271aff99 and Markdown file:explicit:1ca96b5baa8e0bcb64033f04: clean c929ef4b, 19/19 loaded, Dataview pills on, private immutable fixture, cleanup declaration and all privacy flags false. Inspected repeat JSON file:explicit:1ba9f40a06ded5ed93c8b51d and comparison file:explicit:1e440106c322b903b35b9ef0: same-SHA noise evidence, not causal acceptance. Read calibration file:explicit:06185f69398eb2e4dda44b77: 3 low-load runs establish 13/4.5 legacy and 47/28/1.5/27 expanded ceilings; retain them. No epic-symbol entries for this epic or parent phase bob-cli-s9.15.1.8. Current bob-cli has no symvision recipe. No just check-full run.

REMAINING EPIC WORK: (1) 78dcf65f added unconditional successful CopyChipLiveWidget.updateDOM. Direct FakeDocument/buildLiveDecorations repro of old payload -> new payload: eq=false, acceptedReuse=true, DOM still old payload; closures also retain old widget. (2) its test-copy-chips-live-incremental-spans.cjs is not registered in explicit test:unit. (3) New viewport harness waits for DOM presence then requires physical-screen visibility, aborting before any scenario; its family gate covers only three classes, main fixture is bank-only, and Dataview is absent. Copying that new harness onto the baseline does not establish a pre-existing renderer bug. (4) Four surface verdicts lack a valid BOB_BIN. (5) The baseline matrix completed; final load gate timeout is not the approved fallback condition of a baseline gesture that cannot run. (6) Two deployed hashes and deployed smoke remain unverified, and phase .4 mistyped several artifact refs. Validated medium tale sase_plan_editor_acceptance_landing.md covers only fixes/evidence/closeout; no code edits in this review and no successful close attempted.

FOLLOW-UP OUTCOMES (sase_new_task used; all-status searches, last-week sweep, and active-epic review complete):
- .1 #2 missing viewport chip: standalone task declined; new-harness repair stays in epic.
- .2 #2 short TMPDIR -> +1 bob-cli-np. Invalid BOB_BIN -> invocation repair and missing verdicts in tale, no separate product bug.
- .2 #2 bank invalid-fence -> +1 bob-cli-m6; walk-learn/real-key -> +1 bob-cli-m7; queue-card-live/reading -> new ready CI bob-cli-t7.
- .2 shared LP OR11/OR12 in off-clock and event runners -> one ready CI bob-cli-t8. Other event shared-pill look/row-height/progress-link checks -> ready CI bob-cli-t9, related to Reading-specific bob-cli-gi without assuming its root applies.
- .2 task-link cross-note/swap -> ready CI bob-cli-ta; requirement Ctrl+]/Alt+[ file/drop -> ready CI bob-cli-tb; drawer expansion/bold promotion -> ready CI bob-cli-tc. These six new CI tasks are large because cause is unlocalized; source notes distinguish phase-attributed failures from fresh lander reproduction and require exact subcase evidence on rerun.
- .2 snooze Reading tomato -> +1 bob-cli-qs; home-cards -> +1 bob-cli-qr.
- .2 title-block surface-embed-record retry -> ready flake bob-cli-td (medium). Record-walk Promise-collected -> no new flake/+1: the evidence changes tree and environment between failure and pass. Added a related diagnostic note to bob-cli-ov without asserting its null.openFile root cause applies.
- .2 sync refusal and .4 #1 deployed-smoke retry remain epic work. No backlog task.
- .3 #2/#4 matched-matrix retry is one proposal and remains epic work.
- .3 #2/#3 docs proposals and .4 summary: capture-syntax now 5997/6000, historical overage resolved. validation 9281/8000 is a warning, already 8988 before this child, not a hard CI error; no standalone task. Current configuration 6044 and vault-format 6095 overages routed to causally responsible active bob-cli-t2 (t2.1). JSON outputs 6105 -> +1 existing bob-cli-s2 plus issue note on active bob-cli-t2 (t2.4/t2.5 growth). No duplicate umbrella.
- Missing codemirror/state dependency was resolved by npm ci; no new product issue. Parent phase's successor-wiring follow-up is explicitly resolved in its note #3.

Carry every disposition into the eventual close note. The tale must close this epic normally, run symvision if available, mark plan:202612/editor_acceptance_real_app.md done, copy corrected acceptance refs/outcomes to parent phase bob-cli-s9.15.1.8, then verify and close only that phase. Leave bob-cli-s9.15.1 to its waiting land agent. Never force successful nested landing.

[2026-12-03T11:52:47Z · bob-cli-s9.15.1.8.1.land] LAND AUDIT #2 (land--c) — NOT READY TO CLOSE; remaining work proposed as child epic plan "Prove editor parity and finish real-Obsidian acceptance" (parent_bead = this epic).

REVIEWED: this epic, note #1, all four closed phases and every note, plan:202612/editor_acceptance_real_app.md, the remaining-work tale plan:202612/editor_acceptance_landing.md (status done, but its coder chain land--code..land--b stopped after 12 turns on a failing viewport run with no continuation), all land--N transcripts, and the epic commits. bob-plugins: 429a33de 513c6941 78dcf65f c929ef4b d2262132 44a26840 0682f359 67a4518d 13e52c5f. bob-cli: 3853ce41. Heads: bob-plugins b3d5b357 and bob-cli 9a592c46, both at origin/master.

VERIFIED DONE: tale step 1. d2262132's CopyChipLiveWidget.updateDOM refuses reuse unless payload, face text, and face class match. Listener closures then hold an equal payload, and Alt+Click still anchors on the live DOM span. scripts/test-copy-chips-live-incremental-spans.cjs is registered in test:unit and passes; the viewport offline tests pass. Most of step 2's harness repair is landed.

NOT DONE: (a) The latest real viewport run (clean 13e52c5f, BOB_BIN=bob 0.6.0, 480 shim calls, 0 unsupported, no coverage failures) failed 7/27 rebuild comparisons: daily-provider-families-visible, scroll-to-end (72px), switch-to-source-mode (stale bob-calendar-event-time), switch-back-to-live-preview, switch-back-to-long-note, copy-chip-action (transient is-copied), and return-to-live-preview-after-actions. The sanitized report lacks per-field diffs. (b) Card-foot, record-card, intention-card, and frontmatter-takeover still have no valid verdicts, and the chip suites have not been rerun since d2262132. (c) No matched baseline/final matrix exists. (d) No deployed hash or smoke verification, and no docs reconciliation. Child epic phases: viewport-parity, surface-verdicts (parallel); then matched-matrix; then deploy-evidence.

INTEGRATION (post-start drift): 8655c7f0, 4fc2d01b, a11850c0/606b394c, d8456388, c30348e4, the Gap Notes commits 872f2fdd/861186f7/cfffc8b2/da3fc66b, and the docs condenses introduce no duplicate of or conflict with this epic's runner, chip fix, or matrix driver. The new Gaps painter (278e) already uses the shared updateTaskMarkDecorations driver. Its missing editor-performance inventory row is assigned to the deploy-evidence phase. Lander edit in bob-cli: removed the #[path = "native/vault_cache.rs"] that 3853ce41 added. It was a workaround for a stale workspace copy of vault_cache/mod.rs that b8cdc3c9 had already deleted, and it would mask a future E0761 ambiguity. just check passes fmt and type-checks that change, then stops at 3 pre-existing clippy collapsible_if errors (bob-cli-tf). No symvision recipe in bob-cli. No epic-symbol entries for this epic. No just check-full.

FOLLOW-UP OUTCOMES: every note #1 disposition is rechecked and still holds. m6, m7, t7, t8, t9, ta, tb, tc, qs, qr, td, np, ov, and gi are ready. s2 and t2 are closed, and docs:check no longer fails on configuration/vault-format/json-outputs. No child phase proposed anything new after note #1. New this landing, all via /sase_new_task:
- Gaps section caret reveal: gapSectionPaintShouldRebuild ignores update.selectionSet, and test-ledger-tools-gap-section.cjs is not in test:unit. Created small bug bob-cli-tl, related to closed bob-cli-t2. Not epic-caused.
- docs:check hard error: bob-navigation-hotkeys reference at 6077/6000. +1 on bob-cli-rs (now over cap) and a DISCOVERED ISSUE note on active epic bob-cli-t6, whose t6.2/t6.3/t6.8.1.2 commits pushed it over. The same note covers its unregistered test-navigation-hotkeys-vault-root.cjs (4fc2d01b, passes 4/4 directly). Not epic-caused.
- just check clippy gate: +1 on bob-cli-tf with a repro at 9a592c46. Not epic-caused.
- Declined: a separate task for editor-performance inventory rows. Docs reconciliation is this epic's own deploy-closeout work and is carried into the child's deploy-evidence phase.

HANDOFF: the child epic's land agent closes the child, then resumes here. It verifies and closes this epic normally, runs symvision if available, marks plan:202612/editor_acceptance_real_app.md done, copies the corrected acceptance summary to phase bob-cli-s9.15.1.8, and closes only that phase. bob-cli-s9.15.1 stays with its waiting land agent. Never use --force.

[2026-12-03T19:53:58Z · bob-cli-s9.15.1.8.1.5.land] PARENT LANDING RESUMED: reviewed previous landing notes #1/#2, all original phase notes, completed child epic and all four child phases, parent plan, original tale and final parity plan. Rechecked post-child drift and current descendant

… and 16326 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.land/README.md) | [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) | 7 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d226213`](https://github.com/bobs-org/bob-plugins/commit/d22621323c9387b6e7aedb4a4545a327c2c113f9) | fix(editor-acceptance): guard chip reuse and strengthen viewport probe | [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) | 2026-12-02 18:58:24 EST |
| bob-plugins | [`bob-plugins@44a2684`](https://github.com/bobs-org/bob-plugins/commit/44a268404982eafa13569c5730cdcb2fbaa21a85) | fix(e2e): assert viewport-visible Dataview fields | [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) | 2026-12-02 19:08:42 EST |
| bob-plugins | [`bob-plugins@0682f35`](https://github.com/bobs-org/bob-plugins/commit/0682f359526e6c5cd6c77d49ba618926953c227a) | fix(plugins): repair editor viewport acceptance probes | [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) | 2026-12-02 19:36:02 EST |
| bob-cli | [`3853ce4`](https://github.com/bobs-org/bob-cli/commit/3853ce41e30aab746cfd45456bfb7a7cbe98e319) | fix(native): disambiguate vault cache modules | [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) | 2026-12-02 19:45:46 EST |
| bob-plugins | [`bob-plugins@67a4518`](https://github.com/bobs-org/bob-plugins/commit/67a4518dc7ebd2a4bbec7d06565a167582c7a607) | fix(plugins): stabilize editor viewport acceptance | [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) | 2026-12-02 20:01:01 EST |
| bob-plugins | [`bob-plugins@13e52c5`](https://github.com/bobs-org/bob-plugins/commit/13e52c5fe85894b44bf62ec902ab7fdbbd02d2f0) | fix(e2e): restore viewport after selection settles | [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) | 2026-12-02 20:33:08 EST |
| bob-cli | [`a9739ea`](https://github.com/bobs-org/bob-cli/commit/a9739ea08ece404e25339cefbd0ca0102d107a11) | chore(native): drop the redundant vault\_cache path attribute | [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) | 2026-12-03 06:53:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][1] | Recheck all descendant statuses after child completion and before parent close | 4 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][2] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land--2][2] | Reconcile the active editor viewport child epic after the real acceptance run | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land--4][2] | Need the approved acceptance scope and current child disposition | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
