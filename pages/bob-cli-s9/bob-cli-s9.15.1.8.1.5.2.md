# Bead: bob-cli-s9.15.1.8.1.5.2 — Valid card-runner verdicts and chip reruns

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1.5](bob-cli-s9.15.1.8.1.5.md) / bob-cli-s9.15.1.8.1.5.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Assignee:** `bob-cli-s9.15.1.8.1.5.2` · **Size:** medium
**Created:** 2026-12-03 06:55:53 EST · **Closed:** 2026-12-03 07:39:42 EST
**Plan:** [202612/editor\_acceptance\_parity\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_parity_finish.md)

## Description

surface-verdicts: run card-foot, record-card, intention-card, and frontmatter-takeover with a validated Bob binary and short TMPDIR. Rerun the copy/command chip real-app suites on the stale-DOM guard build. Triage each persistent failure against the pre-epic baseline and post-start drift. Fix regressions caused by the editor epic.

## Notes

[2026-12-03T12:39:12Z · bob-cli-s9.15.1.8.1.5.2] Runner table (base | current | rerun | disposition). bob-cli e8c5aa74 clean; bob 0.6.0 sha256 788dbfdb841ef033b45123eaaf88d80db822f002241d538900ea8f357a526711; bob-plugins 751dc496 clean; baseline worktree 52934af1 (detached /tmp, removed after); Obsidian 1.15.1 via /snap/obsidian; validated BOB_BIN=<cargo-target>/debug/bob; TMPDIR=/tmp/btmp; BOB_CLI_DIR=current checkout. Reports+shots under /tmp/surface-verdicts (sanitized, out of repo). card-foot: — | PASS 117/117 | n/a | VALID. record-card full: base 82pass/46fail | current 82/46 | rerun 82/46 | PRE-EXISTING (root: Timed out waiting for demoted embed record card; 45 downstream not-executed; byte-identical counts all three runs). intention-card full: base 82/3 then 81/4 | current 81/4 x2 | PRE-EXISTING (root check display-failure-restores-and-recovers: native Properties container is visible on recovery; trailing editor-empty-double-equals + 2 yesterday-double-equals not-executed on all runs; count flake 82/3 vs 81/4 is timing). frontmatter-takeover: base 75/76 (1 fail) | current 79/80 x2 (1 fail) | PRE-EXISTING (sole fail home-card-gestures-live: Timed out waiting for Area drawer opens on -; current tree adds 4 passing checks); verdict line GO (reading only; live preview keeps per-row hiding); 0 consoleExceptions. copy-chips base (exercises look+author libs: runLookCases/runAuthoringCases required by the base runner): PASS E2E (Alt+Click, Mod+Shift+Y save, reversed visual wrap, palette open, byte-identical note). command-chips base (requires look lib): PASS E2E incl. 7 look cases (rest/hover/tooltip/click-green byte-exact). command-chips-keymap: PASS E2E. Stale-DOM guard build d2262132 confirmed by passing chip reruns. No editor-epic (s9.15.1.*) regression: every persistent failure reproduces byte-identically on pre-epic baseline 52934af1 with Bob fixed. Post-start drift (Root Card a11850c0/606b394c, cabinet branches d8456388, areas c30348e4, vault re-root 4fc2d01b, Gaps series) needs no separate disposition: failures predate it on baseline.

[2026-12-03T12:39:20Z · bob-cli-s9.15.1.8.1.5.2] PROPOSED FOLLOW-UP: record-card full runner fails 46/128 on demoted-embed entry (Timed out waiting for demoted embed record card) identically on pre-epic baseline 52934af1 and current 751dc496 — pre-existing, needs owner + fix.

[2026-12-03T12:39:25Z · bob-cli-s9.15.1.8.1.5.2] PROPOSED FOLLOW-UP: intention-card display-failure-restores-and-recovers fails (native Properties container stays visible after malformed-metadata recovery) identically on baseline 52934af1 and current 751dc496 — pre-existing, needs owner + fix.

[2026-12-03T12:39:29Z · bob-cli-s9.15.1.8.1.5.2] PROPOSED FOLLOW-UP: frontmatter-takeover home-card-gestures-live fails (Timed out waiting for Area drawer opens on -) identically on baseline 52934af1 and current 751dc496 — pre-existing, needs owner + fix; not covered by bob-cli-qr (different subcases).

[2026-12-03T12:39:42Z · bob-cli-s9.15.1.8.1.5.2] Verified: all 10 suites executed with validated BOB_BIN (bob 0.6.0, sha 788dbfdb) and short TMPDIR. Valid verdicts: card-foot PASS 117, copy-chips PASS, command-chips PASS, command-keymap PASS. Three persistent failures (record-card demoted-embed timeout 82/46; intention-card fail-open recovery 81/4; takeover Area drawer 79/80) each reproduced identically on detached pre-epic baseline 52934af1 with Bob fixed — no s9.15.1 regression, recorded as pre-existing with three PROPOSED FOLLOW-UP notes. Runner table + SHAs on bead note. Both checkouts clean; baseline worktree removed. No epic-symbol entries. Note: staged monitor z2m17z never started (stuck staged, pid null); it was superseded by direct inline execution — if it ever launches, its follow-up should stand down, bead is closed.

## Dependencies

- **Blocks:** [bob-cli-s9.15.1.8.1.5.3](bob-cli-s9.15.1.8.1.5.3.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.2.md) | [bob-cli-s9.15.1.8.1.5.2](bob-cli-s9.15.1.8.1.5.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.4][1] | Need prior phase evidence tables and refs for acceptance summary | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md

<!-- sase:referenced-by:end -->
