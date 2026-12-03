# Bead: bob-cli-s9.15.1.8.1.5.4 — Deploy, smoke, reconcile docs, and summarize acceptance

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1.5](bob-cli-s9.15.1.8.1.5.md) / bob-cli-s9.15.1.8.1.5.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Assignee:** `bob-cli-s9.15.1.8.1.5.4` · **Size:** small
**Created:** 2026-12-03 06:55:53 EST · **Closed:** 2026-12-03 14:35:34 EST
**Plan:** [202612/editor\_acceptance\_parity\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_parity_finish.md)

## Description

deploy-evidence: sync and hash-verify every editor-epic bundle, run the deployed-vault smoke, reconcile the editor-performance inventory and validation docs, rerun the package gates, and write the corrected acceptance summary.

## Notes

[2026-12-03T19:35:17Z · bob-cli-s9.15.1.8.1.5.4] DEPLOY-EVIDENCE ACCEPTANCE SUMMARY (phase bob-cli-s9.15.1.8.1.5.4, 2026-12-03)

1. Deploy verification
- `cargo build` in bob-cli c37870e7b; BOB_BIN=<cargo-target>/debug/bob, bob 0.6.0, executable bit set. TMPDIR=/tmp/btmp.
- `bob plugins sync` (no -F) on bob-plugins e1031d4c: exit 0, "0 copied - 0 skipped - 34 unchanged" (one vault warning: bob-emoji tracks 4 files in vault Git; bob never runs `git rm --cached`).
- Deployed `main.js` SHA256 equals committed `main.js` for all six editor-epic bundles: block-id-prompt 1594eb19, bob-chips 4448e144, bob-command-mode b4987248, bob-ledger-tools 0de6b644, bob-navigation-hotkeys 3e496ff5, task-status-cycler 524d2af4.
- `xvfb-run -a node scripts/obsidian-startup-smoke.cjs -e /snap/bin/obsidian --deployed-vault ~/bob`: PASS. Source e1031d4c, layout-ready 419 ms (budget 30000), heap peak 50.7 MiB (budget 1.5 GiB), relation ready, 0 exceptions/rejections/crashes, editor live+source ok on 2026/20261027.md and tasks/note-a.md.

2. Viewport parity (from phase .1 notes; clean tree e1031d4c, bob-cli e8c5aa74, BOB_BIN bob 0.6.0, fixture 2026-12-02, schema v1, Tasks 8.6.0, Dataview 0.5.68 LP pills on)
- Two consecutive runs PASS, 27/27 rebuild comparisons matched, coverage failures [], bobShim 473 calls / 0 unsupported. Builds identical both runs: bob-ledger-tools 1.187.1 (0de6b644), bob-chips 0.16.0 (4448e144). Mode flips via editor:toggle-source with 1 layout change each way; copy feedback settled before comparison.
- Per-step outcome, all 27 matched in both runs (full table from phase .1 note #2):
| # | Step | Run 1 | Run 2 |
|---|------|-------|-------|
| 1 | initial-live-preview | match | match |
| 2 | canonical-bank-row-visible | match | match |
| 3 | daily-provider-families-visible | match | match |
| 4 | scroll-to-end | match | match |
| 5 | scroll-back-to-start | match | match |
| 6 | fold-heading | match | match |
| 7 | unfold-heading | match | match |
| 8 | fold-list-block | match | match |
| 9 | unfold-list-block | match | match |
| 10 | insert-newline-above-viewport | match | match |
| 11 | delete-newline-above-viewport | match | match |
| 12 | undo-redo-edit | match | match |
| 13 | undo | match | match |
| 14 | redo | match | match |
| 15 | undo-restore | match | match |
| 16 | switch-to-source-mode | match | match |
| 17 | switch-back-to-live-preview | match | match |
| 18 | multiple-nonempty-selections-enter-tokens | match | match |
| 19 | multiple-selections-leave-tokens | match | match |
| 20 | switch-to-cross-note-target | match | match |
| 21 | switch-back-to-long-note | match | match |
| 22 | cross-note-metadata-only-refresh | match | match |
| 23 | shared-clock-time-only-refresh | match | match |
| 24 | disable-and-reenable-ledger-tools-and-chips | match | match |
| 25 | copy-chip-action | match | match |
| 26 | dependency-chip-opens-target | match | match |
| 27 | return-to-live-preview-after-actions | match | match |
- Fixes behind the pass: 264-plugin-task-reqs.js liveness now belongs to the plugin instance (regression test added; A/B revert brings back exactly 3 data-tooltip-position mismatches); probe artifacts fixed without loosening any Bob row (copy dwell settle, toggle-source gesture, editor-container text-label scoping); clientHeight:0 explained (editorState never collected it; probe now measures cm.scrollDOM).

3. Surface verdicts (from phase .2 notes; bob-cli e8c5aa74, bob 0.6.0 sha788dbfdb, bob-plugins 751dc496, baseline 52934af1, Obsidian 1.15.1, BOB_BIN validated, TMPDIR=/tmp/btmp)
- card-foot: PASS 117/117. copy-chips base (look+author libs): PASS E2E. command-chips base (7 look cases): PASS E2E. command-keymap: PASS E2E.
- record-card full: 82 pass / 46 fail (root: demoted-embed entry timeout; 45 downstream not-executed), byte-identical on baseline: PRE-EXISTING.
- intention-card full: 81 pass / 4 fail (native Properties fail-open recovery + 2 not-executed), byte-identical on baseline: PRE-EXISTING (81/4 vs 82/3 baseline flake is timing).
- frontmatter-takeover: 79/80 (sole fail: Area drawer opens on `-` timeout), byte-identical on baseline: PRE-EXISTING. Verdict line stays GO (reading only).
- No s9.15.1.* regression: every persistent failure reproduces byte-identically on the pre-epic baseline with Bob fixed. Post-start drift needs no separate disposition.

4. Calibration (unchanged, enforced by gates)
- Historical ceilings: typing 13 ms, cursor+scroll 4.5 ms. Expanded: typing 47, cursor+scroll 28, pure selection 1.5, viewport-only 27 ms. First-use costs reported, never budgeted. Never raise.

5. Matched baseline-versus-final gesture matrix (from phase .3 notes; final e1031d4c, bob-cli 1b566fd65, BOB_BIN bob 0.6.0 sha18bb7dea rebuilt, Obsidian 1.15.1, node v22.14.0, fixture 2026-12-02, input fingerprint e67fd0ca, tool sha a6caeba1)
- Focused all-enabled probe: 19/19 loaded, clean source, metadata-index wait 61523 ms, private-copy provenance, teardown, zero unsupported.
- Matrix: 3 scenarios x (10 samples, 3 warmups); 5 builds differ baseline->final (chips, command-mode, ledger-tools, nav-hotkeys, cycler), 7 identical; CPU leaf-frame self time + Long Tasks present; sentinel/privacy scan zero hits.
- Steady-state medians baseline->final: all-enabled open_today 1558.65->733.80 (-52.92%), walk 405.70->1829.45 (+350.94%), close_task 2116.70->2131.90 (+0.72%), dependency_edit 3161.90->2889.20 (-8.62%), type 35.30->29.65 (-16.01%), switch_note 534.40->456.15 (-14.64%), save 70.30->59.80 (-14.94%); without-ablation open_today 759.55->1282.55 (+68.86%), walk 1659.45->2067 (+24.56%), close_task 2113.90->2157.80 (+2.08%), dependency_edit 2994.15->2532.35 (-15.42%), type 40->30 (-25%), switch_note 470.70->537.65 (+14.22%), save 69.60->65.65 (-5.68%); third-party open_today 415.05->97.60 (-76.48%), type 11.15->12.20 (+9.42%), switch_note 1799.30->60 (-96.67%), save 21.75->21.85 (+0.46%).
- Disclosures: final tree includes post-start drift (Root Card, cabinet branches, vault re-root, Gaps series), so ablation composition is not a pure editor delta; high variance throughout (unknown CPU fraction 24-98%); no speedup inferred; no Mac speedup claimed.
- Published: baseline.json file:explicit:f022c6fe165afd5855fd18aa, baseline.md file:explicit:72d89d5eab182356c28cae43, final.json file:explicit:e0b1e873f69dde4870e503ac, final.md file:explicit:f73495d8c35391c98157211e, comparison.json file:explicit:a67efad7874ba845791c6e7b, comparison.md file:explicit:6c106aba902736edac7d6d81.
- Mac limitation: Mac best-effort attempt already recorded on the parent epic; no Mac speedup is claimed anywhere.

6. Docs reconciled this phase (bob-plugins, both trees clean before and no source changes)
- editor-performance.md: added row for 278e-plugin-gap-section-paint.js (D/V/E/M via shared driver, selectionSensitive; selection gap tracked by bob-cli-tl); added rows for 676 (D/E, effect-owned flash registered by 490), 677d (D/E, rail marks registered by 490), 677f (D/S/E, cursor-line-gated cue registered by 490), 199a (D/S/E typing assist + arm field, no decorations), 199c (D/keymap input handler + keymaps, no decorations/listener); 676a confirmed command-only with no editor extension (noted on the 490 row).
- validation.md: added final viewport acceptance (27/27 x2 + probe mechanics), card-foot 117/117, record-card 82/46 and intention-card 81/4 pre-existing verdicts, takeover 79/80 pre-existing verdict, chip rerun PASS lines, and the six published matrix refs with medians/disclosures. Condensed record-card stage prose and takeover matrix prose to compensate: 9308 -> 9275 prose words (cap 8000 is a warning, not an error). Every pre-existing evidence link kept.

7. Package gates rerun this phase (BOB_CLI_DIR=current checkout, BOB_BIN=fresh bob 0.6.0)
- `npm run build`: exit 0, all bundles unchanged.
- `npm run validate`: exit 0, 12/12 valid.
- `npm run docs:gen`: exit 0, no-op (only the two hand-edited develop pages differ).
- `npm test`: exit 0, 11136 + 44 pass, 0 fail. First attempt without BOB_BIN showed 3 failures, all environmental and resolved by the supported invocation: (a) node_modules absent -> `npm ci` restored it (daily-context-incremental + full-file pass); (b) stale `<bob-cli-checkout>/target/debug/bob` (bob 0.5.0, Nov 17, predates `bob task relate`) was picked by the relate test via BOB_CLI_DIR fallback -> setting BOB_BIN to the fresh build passes (see PROPOSED FOLLOW-UP); (c) editor-update CPU perf file failed once under load, passes on the supported rerun.
- `npm run docs:check`: exit 0, all gates passed; single expected budget warning (validation.md 9275/8000 develop cap). The anticipated reference/plugins/bob-navigation-hotkeys.md over-cap failure did not reproduce.
- `just check` in bob-cli was not rerun (no bob-cli file changed); the known bob-cli-tf clippy stop stands as recorded.

8. Follow-up dispositions
- Pre-existing failures stay with their trackers; do not refile: bob-cli-m6, m7, t7 (bank UI); t8 (off-clock OR11/12); t9 + bob-cli-gi (event pills); ta (task-link cross-note/swap); tb (requirement file/drop); tc (drawer expansion/bold); qs (snooze Reading tomato); qr (home-cards); np (long TMPDIR); td (title-block flake); ov (record-walk diagnostic); tl (Gaps caret reveal + unregistered test); rs + t6 note (nav-hotkeys page cap, unregistered vault-root test); tf (clippy gate). Phase .2 filed three PROPOSED FOLLOW-UP notes (record demoted-embed, intention fail-open, takeover Area drawer) on its own bead.

[2026-12-03T19:35:21Z · bob-cli-s9.15.1.8.1.5.4] PROPOSED FOLLOW-UP: stale <bob-cli-checkout>/target/debug/bob (bob 0.5.0, Nov 17) shadows the gate: test-ledger-tools-task-relate.cjs falls back to it via BOB_CLI_DIR when BOB_BIN is unset and fails on `bob task relate`; supported runs set BOB_BIN to a fresh build. Decide whether to refresh, remove, or gitignore that stale target binary.

[2026-12-03T19:35:34Z · bob-cli-s9.15.1.8.1.5.4] Deploy-evidence done and verified: sync no-op (34 unchanged), six bundl

… and 408 more characters

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.8.1.5.3](bob-cli-s9.15.1.8.1.5.3.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.4/README.md) | [bob-cli-s9.15.1.8.1.5.4](bob-cli-s9.15.1.8.1.5.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e8ec152`](https://github.com/bobs-org/bob-plugins/commit/e8ec152db39e374912ff76c352bde110c71cc552) | docs(bob-plugins): record editor deploy evidence and validation matrix | [bob-cli-s9.15.1.8.1.5.4](bob-cli-s9.15.1.8.1.5.4.md) | 2026-12-03 14:36:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.4][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][2] | Need the child scope and notes | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md

<!-- sase:referenced-by:end -->
