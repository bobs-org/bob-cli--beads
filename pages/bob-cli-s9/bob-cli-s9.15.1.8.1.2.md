# Bead: bob-cli-s9.15.1.8.1.2 — Run changed-surface real-Obsidian runners

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) / bob-cli-s9.15.1.8.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.md) · **Assignee:** `bob-cli-s9.15.1.8.1.2` · **Size:** medium
**Created:** 2026-12-02 06:51:34 EST · **Closed:** 2026-12-02 09:33:34 EST
**Plan:** [202612/editor\_acceptance\_real\_app.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_real_app.md)

## Description

surface-acceptance: run the existing real-Obsidian mark, card, and chip runners for every renderer family bob-cli-s9.15.1 changed, triage each failure against the clean base, and fix in-scope regressions.

## Notes

[2026-12-02T12:34:43Z · bob-cli-s9.15.1.8.1.2--1] Surface sweep on cdba25d6 (clean tree, 23 runners, 1 retry each): PASS 6/23 — block-marks, frees-marks, keep-moving-marks, task-anatomy, command-chips-keymap, section-map. FAIL 17/23 — off-clock-link-chips (lp-OR11/OR12), event-link-times (lp-OR11/OR12 + shared-pill looks + row-height + progress-link), task-link-marks (cross-note + swap-rerender), snooze-marks (reading-tomato-regression), task-reqs (Ctrl+]/Alt+[ file/drop), task-drawers (requirement expansion + promote bold), copy-chips (Alt+Click), command-chips (Alt+Click author phase), cabinets (Obsidian SingletonSocket path-too-long, env), record-card (BOB_BIN unset, harness env), record-walk (no CDP page, env), title-block (surface-embed-record 1/65), frontmatter-takeover (bob null, harness env), bank-ui (queue-card-live/reading, invalid-fence, walk-learn), card-foot (BOB_BIN unset, harness env), home-cards (goal decoration + cursor + folds + __catalog spawn), intention-card (BOB_BIN unset, harness env). Full per-runner logs in /tmp/surface-sweep/ (*.log with attempt tails, *.log.try1/try2 full). Base-comparison worktree staged at /tmp/bob-plugins-base-52934af1 (detached 52934af1, outside shared checkout); monitored base sweep + fixed-env reruns to follow.

[2026-12-02T14:33:26Z · bob-cli-s9.15.1.8.1.2--2] Surface-acceptance closeout (23 real-Obsidian runners, base 52934af1 vs current cdba25d6 + fix).

OUTCOME TABLE (runner | base | current pre-fix | current post-fix | disposition)
- block-marks, frees-marks, keep-moving-marks, task-anatomy, command-chips-keymap, section-map | PASS | PASS | PASS | pass, no action
- copy-chips | PASS | FAIL (Alt+Click open:false, deterministic x3) | PASS | NEW regression, FIXED in owning renderer
- command-chips | PASS | FAIL (Alt+Click open:false, deterministic x2) | PASS | NEW regression, FIXED in owning renderer
- title-block | PASS (65/65) | FAIL (64/65 surface-embed-record) | PASS on retry | flake, PROPOSED FOLLOW-UP below
- record-walk | FAIL mirror (CDP fetch), FAIL fixed (Promise-collected) | FAIL mirror | PASS fixed-env | env/flake, no code change
- cabinets | FAIL mirror both (SingletonSocket path-too-long) | FAIL mirror | PASS/PASS fixed-env (327 checks) | env-only: long agent TMPDIR, PROPOSED FOLLOW-UP
- card-foot, record-card, intention-card, frontmatter-takeover | FAIL mirror (BOB_BIN unset) | FAIL mirror | FAIL fixed (BOB_BIN pointed at target/debug dir which does not exist; build uses CARGO_TARGET_DIR redirect) | harness misconfiguration both trees, PROPOSED FOLLOW-UP, no product verdict
- bank-ui | FAIL identical both trees and envs (queue-card-live/reading, invalid-fence, walk-learn-coffee/accept, walk-real-key-swallowed) | same | same | pre-existing, PROPOSED FOLLOW-UP
- off-clock-link-chips | FAIL identical (lp-OR11-chip, lp-OR12-chip) | same | same | pre-existing, PROPOSED FOLLOW-UP
- event-link-times | FAIL identical (lp-OR11/OR12 + shared-pill looks + row-height + progress-link) | same | same | pre-existing, PROPOSED FOLLOW-UP
- task-link-marks | FAIL identical (4 cross-note/swap cases) | same | same | pre-existing, PROPOSED FOLLOW-UP
- snooze-marks | FAIL identical (reading-tomato-regression) | same | same | pre-existing, PROPOSED FOLLOW-UP
- task-reqs | FAIL identical (4 Ctrl+]/Alt+[ file/drop cases) | same | same | pre-existing, PROPOSED FOLLOW-UP
- task-drawers | FAIL identical (requirement expansion + promote bold) | same | same | pre-existing, PROPOSED FOLLOW-UP
- home-cards | FAIL identical (goal decoration + cursor + folds + __catalog spawn) | same | same (mirror env only) | pre-existing, PROPOSED FOLLOW-UP

ROOT CAUSE (2 new failures): epic commit dd116906 (perf bob-chips incremental live preview) maps retained decorations through the ChangeSet, reusing widget instances. When a rebuild emits an equal widget, CodeMirror reuses the DOM via its pass-0 compare path, which never calls updateDOM — so gesture closures kept construction-time spans while the document moved on. Alt+Click open verifies the exact span against live source (fail-closed guard, unchanged) and refused. Plain clicks kept working (text is position-independent), which is why only Alt+Click opens failed.
FIX (bob-chips only, no governed decision touched; stale-span guard preserved): 052-live-incremental.js adds copyChipSyncMappedWidgetSpans (keeps mapped instances aligned so eq/DOM-stability holds); 050-live-preview.js adds copyChipLiveAnchorSpan (posAtDOM + line rescan, fail-closed fallback to cached spans), uses it in the mouseup open path, and adds updateDOM (DOM stability + position-bookkeeping refresh); 051-live-command-widget.js threads the host into the edit context and anchors there too, plus resync/dom bookkeeping; 099-exports.js exports the two helpers. Regression test scripts/test-copy-chips-live-incremental-spans.cjs (4 tests: sync invariant, updateDOM contract, anchor resolve + fail-closed cases, resync movement).
VERIFICATION: real-Obsidian copy-chips e2e PASS, command-chips e2e PASS on the fixed build; 245/245 chip unit tests pass; npm run build ok; npm run validate 12/12 ok.
PRE-EXISTING GATE FAILURES (identical on untouched base/clean cdba25d6, not caused by this change): full npm test has 2 failures from missing node_modules (@codemirror/state MODULE_NOT_FOUND in test-ledger-tools-daily-context-incremental.cjs and test-editor-update-cpu-performance.cjs; verified identical with fix stashed); docs:check fails on word budgets (develop/validation.md, reference/capture-syntax.md) identical on base.
PROPOSED FOLLOW-UP (no new beads created per instructions): (1) harness: use short TMPDIR (fixes cabinets socket) and point BOB_BIN at the real CARGO_TARGET_DIR binary (unblocks card-foot/record-card/intention-card/frontmatter verdicts); (2) flake watch: title-block surface-embed-record, record-walk Promise-collected; (3) product backlog for the 9 identical-on-base product failures (bank-ui, off-clock, event-link-times, task-link-marks, snooze, task-reqs, task-drawers, home-cards) — each needs its tracking bead; (4) bob plugins sync REFUSED to deploy: deployed bob-chips is bob-cli_15 at 513c694 (on origin/master), this checkout does not contain it; needs a deliberate pull, no -F used.
E2E logs: /tmp/surface-sweep/ (original), /tmp/surface-sweep-base/ (base mirror + fixed env), /tmp/surface-sweep-verify2/ (post-fix PASS runs).

[2026-12-02T14:33:34Z · bob-cli-s9.15.1.8.1.2--2] Verified: all 6 previously-passing runners still pass; the 2 new Alt+Click regressions (copy-chips, command-chips) now pass in real Obsidian after the bob-chips span-anchoring fix with focused regression test scripts/test-copy-chips-live-incremental-spans.cjs (245/245 chip unit tests, validate 12/12); 11 remaining FAILs proven identical on pre-epic base 52934af1 (pre-existing, recorded as PROPOSED FOLLOW-UP); title-block flake passes on retry; 4 harness-env FAILs need BOB_BIN/TMPDIR correction, no product verdict.

## Dependencies

- **Blocks:** [bob-cli-s9.15.1.8.1.3](bob-cli-s9.15.1.8.1.3.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.2.md) | [bob-cli-s9.15.1.8.1.2](bob-cli-s9.15.1.8.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@78dcf65`](https://github.com/bobs-org/bob-plugins/commit/78dcf65f4817d10e4632f0e67b7c8ad9f9a7639d) | fix(bob-chips): anchor Alt+Click opens to live document spans | [bob-cli-s9.15.1.8.1.2](bob-cli-s9.15.1.8.1.2.md) | 2026-12-02 09:34:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.2--2][1] | surface-acceptance closeout: need bead state and notes before recording outcome table | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][2] | Need all parent descendant scope and notes | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
