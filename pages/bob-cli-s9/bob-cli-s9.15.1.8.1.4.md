# Bead: bob-cli-s9.15.1.8.1.4 — Deploy, smoke, and reconcile acceptance evidence

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) / bob-cli-s9.15.1.8.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.md) · **Assignee:** `bob-cli-s9.15.1.8.1.4` · **Size:** small
**Created:** 2026-12-02 06:51:34 EST · **Closed:** 2026-12-02 17:36:06 EST
**Plan:** [202612/editor\_acceptance\_real\_app.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_real_app.md)

## Description

deploy-closeout: verify deployed builds, run the focused real-Obsidian smoke, reconcile validation and editor-performance docs with final coverage and results, rerun package gates, and write the acceptance summary.

## Notes

[2026-12-02T22:35:47Z · bob-cli-s9.15.1.8.1.4] PROPOSED FOLLOW-UP: re-run clean bob plugins sync (no -F) and the --deployed-vault smoke gate after the ws15 (bob-ledger-tools) and ws25 (bob-navigation-hotkeys) agents land; their dirty deploys at 8655c7f currently block the deployed-build verification

[2026-12-02T22:36:06Z · bob-cli-s9.15.1.8.1.4] ACCEPTANCE SUMMARY — deploy-closeout (bob-cli-s9.15.1.8.1.4), athena, 2026-12-02

Tree: bob-plugins @ 8655c7f0766445b62a69ec84f8c62a02a0caa09e, clean, == origin/master.
Zero repo edits this phase (docs and code verified, not changed).

1. DEPLOY VERIFICATION (partial — blocked by running siblings, no -F used)
- `bob plugins sync --dry-run`: 10/12 plugins byte-identical to committed main.js,
  including every s9.15.1-changed family except the two below: block-id-prompt,
  bob-chips, bob-command-mode, task-status-cycler MATCH.
- Refused (correctly, per AGENTS.md — agents in ws15/ws25 still RUNNING): bob-ledger-tools
  (dirty deploy from ws15 @8655c7f, 22:26:53Z) and bob-navigation-hotkeys (dirty deploy
  from ws25 @8655c7f, 22:22:13Z). Deployed bytes match no commit; overwriting would
  discard in-flight work. No -F passed, Bryan not asked.

2. SMOKE
- Isolated scratch smoke PASS (exit 0): source 8655c7f, layout-ready 338 ms (budget
  30 s), heap peak 61.1 MiB (budget 1.5 GiB), relation index ready, 0 non-Markdown
  keys/reads, 4/4 editor mounts (daily+ordinary x live+source), 0 exceptions/rejections/crashes.
  Report: /tmp/obsidian-smoke-deploy-closeout.json.
- `--deployed-vault /home/bryan/bob` gate: blocked at pre-check with drift on exactly
  the 2 refused plugins above (expected while sync refuses). Report: /tmp/obsidian-smoke-deployed.json.

3. DOCS RECONCILIATION (verified current, no edits)
- editor-performance.md: inventory dispositions, legacy (13 ms / 4.5 ms) and expanded
  (47 / 28 / 1.5 / 27 ms) ceilings, calibration runs, and movement counters all match
  the final state.
- validation.md: viewport probe, metadata-index wait, dependency-edit gesture with Tasks-cache
  wait, matched background and gesture comparison modes, and artifact publication all documented.
- No edits made: validation.md is already 9281 words against the 8000 cap, and
  docs:check word-budget failures reproduce on the untouched tree (see 5).

4. PACKAGE GATES (bob-plugins @ 8655c7f, clean)
- npm run build: PASS (all bundles current).
- npm test unit stage: 11041 pass / 0 fail. Perf stage: 43/44 on first run — legacy
  typing budget missed 13.52 vs 13 ms under host load 23.9 (calibration requires load
  <5; several agents ran matrices concurrently). Single-file retry: 9/9 PASS, so the
  miss was contention noise, not a regression. Expanded-workload assertions passed both times.
  (First run also showed 2 MODULE_NOT_FOUND failures from a stale node_modules missing
  @codemirror/state; `npm ci` restored the locked dep and both files pass since.)
- npm run validate: 12/12 plugins valid. npm run docs:gen: PASS, no tree changes.
- npm run docs:check: FAILS only on pre-existing word budgets (validation 9281/8000 +
  4 reference files over 6000) with zero local edits — reproduces identically on the
  clean tree; same failure already recorded by phase .3.

5. PRIOR-PHASE EVIDENCE CARRIED FORWARD
- Viewport probe (.1): harness fails identically on pre-epic base 52934af1
  (missing bob-run-chip in initial snapshot) — pre-existing; later scenarios unexercised.
- Surface sweep (.2): 2 new Alt+Click regressions fixed in bob-chips (copy/command chips
  e2e PASS post-fix); 9 product failures identical on base = pre-existing; harness-env
  verdicts pending (short TMPDIR, real BOB_BIN).
- Real-app matrix (.3): no causal baseline-vs-final comparison possible (final-matrix load
  gate timed out at 120 min after the 52934af1 baseline matrix completed unpublished).
  Fallback same-SHA two-matrix repeat on c929ef4b published; focused all-enabled probe
  19/19 plugins PASS. Mac (roost off, battery 44%) unmeasured. Artifacts: probe
  file:explicit:a3755abba9b7d66bd271ff file:explicit:1ca96b5baa8e0bcb64033f04; repeat
  file:explicit:1ba9f40a06ded5ed93c8b51d file:explicit:6fc38ee1deb5c825a7fe8830,
  file:explicit:c1af717a278236ca994501fd file:explicit:f8206684464c8ba08d5,
  comparison file:explicit:dfe2df2246807b4d80e5 file:explicit:1e440106c322b903b35b9ef0.
- Calibration: legacy 13/4.5 ms, expanded 47/28/1.5/27 ms (artifact file:explicit:06185f69398eb2e4dda44b77).
  Accepted pre-epic baseline file:explicit:9a6ac033e191a03a2f5104b2 (+repeat file:explicit:b4247d85a1102092eee5f0f2).

6. EPIC SYMBOLS: `sase bead epic-symbols bob-cli-s9.15.1.8.1.4` reports no entries.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.8.1.3](bob-cli-s9.15.1.8.1.3.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.4/README.md) | [bob-cli-s9.15.1.8.1.4](bob-cli-s9.15.1.8.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][1] | Need all parent descendant scope and notes | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
