# Bead: bob-cli-s9.15.1.8.1.3 — Matched real-app gesture comparison and publication

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) / bob-cli-s9.15.1.8.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.md) · **Assignee:** `bob-cli-s9.15.1.8.1.3` · **Size:** medium
**Created:** 2026-12-02 06:51:34 EST · **Closed:** 2026-12-02 17:24:14 EST
**Plan:** [202612/editor\_acceptance\_real\_app.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_real_app.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:1ba9f40a06ded5ed93c8b51d | attached via sase artifact create --bead |
| related | file:explicit:1ca96b5baa8e0bcb64033f04 | attached via sase artifact create --bead |
| related | file:explicit:1e440106c322b903b35b9ef0 | attached via sase artifact create --bead |
| related | file:explicit:6fc38ee1deb5c825a7fe8830 | attached via sase artifact create --bead |
| related | file:explicit:a3755abba9b7d6bd271aff99 | attached via sase artifact create --bead |
| related | file:explicit:c1af717a278236ca994501fd | attached via sase artifact create --bead |
| related | file:explicit:dfe2df2246807b931e4d80e5 | attached via sase artifact create --bead |
| related | file:explicit:f8206684464bbd386c4a08d5 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

real-app-matrix: extend the repeat driver to a matched baseline-versus-final gesture comparison, run the focused probe and the matched three-scenario matrices under the monitor, publish sanitized reports, and attempt the Mac best-effort.

## Notes

[2026-12-02T14:49:03Z · bob-cli-s9.15.1.8.1.3] Driver change: --compare-plugin-root now compares full three-scenario gesture matrices (obsidian-perf-matrix-baseline/final/comparison). Repeat unit tests 11/11. npm run build, npm test (unit+perf), and npm run validate passed. docs:check still fails pre-existing word budgets on develop/validation.md and reference/capture-syntax.md. Launching the focused all-enabled probe then the matched matrices under the monitor (fixture 2026-12-02, baseline 52934af1).

[2026-12-02T22:23:42Z · bob-cli-s9.15.1.8.1.3--1] Matched real-app publication for bob-cli-s9.15.1.8.1.3 (athena, fixture 2026-12-02).

DISCLOSE: no causal real-app comparison was possible. The matched baseline-versus-final pair failed after the baseline three-scenario matrix completed at 52934af1: the below-5 load gate for the final matrix timed out at 120 minutes (host load stayed 5–28). The driver published no obsidian-perf-matrix-baseline/final/comparison files. Fallback was the existing final-only two-matrix repeat on SHA c929ef4b5859b5a6e38a694f5644a683d7a6de23.

Driver (already landed): c929ef4b feat(perf): compare gesture matrices across plugin checkouts. --compare-plugin-root now compares full three-scenario gesture matrices.

FOCUSED PROBE (all-enabled, -r 1 -w 0, clean source):
- SHA c929ef4b; pluginSourceDirty false; host athena; Bob 0.6.0; Obsidian 1.15.1
- Loaded 19/19 verified: block-id-prompt 1.46.1, bob-articles 0.6.1, bob-chips 0.16.0, bob-command-mode 0.7.0, bob-emoji 0.2.0, bob-ledger-tools 1.184.0, bob-mail 0.3.0, bob-navigation-hotkeys 2.113.0, bob-project-tasks 1.2.0, bob-vim-surround 1.5.2, bob-vim-yank-flash 0.1.1, dataview 0.5.68, mrj-jump-to-link 0.6.2, obsidian-linter 1.35.0, obsidian-relative-line-numbers 3.0.0, obsidian-tasks-plugin 8.6.0, obsidian-vimrc-support 0.10.2, task-status-cycler 1.65.4, templater-obsidian 2.26.0
- metadataIndexWaitMs 60757; cold process 4947 ms; census reload 45680 ms; Long Tasks 249
- Fixture provenance: effectiveDay 2026-12-02; privateCopy true; sourceAccess read-only bind mount; sourceUnchanged true; sourceChangedDuringProfile false; scratch fingerprint da4b0b0fd636503a6d448de3049dc2240cf1b77be29ce3bb8de4bf7b3edb4ef1 (7666 markdown files)
- Teardown: profileAndVaultDirectories "private temporary root; deleted after aggregation"
- Artifacts: file:explicit:a3755abba9b7d6bd271aff99 (JSON) file:explicit:1ca96b5baa8e0bcb64033f04 (Markdown)

FINAL-ONLY SAME-SHA REPEAT (10 samples, 3 warmups, frozen input fingerprint 00f3b1380e91180a90039f929467fba49eb39761a9ea34246ccd42607c4e69e6, fixture fingerprint 0ab9d34efd6206c9a56c9680e38651ac3c1411bce3b0b43e2c76e98fc35e7266, config 01a91c81825852cf5a941bbf9e8d8bd9c682a085ccfbfea41d5626b83f12c750):
- pluginSourceDirty false; SHA c929ef4b; loaded 19/19 (all-enabled and ablation) and 7/7 (third-party-only); same versions as the probe
- Ablation plugin-set difference: none (absent-by-design: bob-copy-chips, metadata-menu). Not a speedup.
- all-enabled medians (ms) run1 → run2: open_today 714.30→703.85 (−1.46%); walk 1960.55→3934.35 (+100.68%); close_task 2258.90→2357.05 (+4.35%); dependency_edit 3376.00→3837.60 (+13.67%); type 99.25→87.70 (−11.64%); switch_note 461.65→462.90 (+0.27%); save 142.45→128.30 (−9.93%)
- all-enabled first-use (ms) run1: open_today 3207.1, walk 5955.7, close_task 2152.9, dependency_edit 2950, type 110, switch_note 2408.7, save 132.6
- all-enabled metadataIndexWaitMs 60517 / 57421; Long Tasks 1342 / 1406; unknown CPU 66.0% / 66.6%
- Largest absolute median difference: 195.55% (third-party-only switch_note). Same-host same-SHA noise; not a product speedup.
- Instrumentation incomplete: editorExtensions, viewPluginFactory
- Artifacts: run1 file:explicit:1ba9f40a06ded5ed93c8b51d file:explicit:6fc38ee1deb5c825a7fe8830; run2 file:explicit:c1af717a278236ca994501fd file:explicit:f8206684464bbd386c4a08d5; comparison file:explicit:dfe2df2246807b931e4d80e5 file:explicit:1e440106c322b903b35b9ef0

SENTINEL/PRIVACY: JSON privacy flags all false (no note text/names, private paths, raw profiles, or errors). Re-scan found no /home/bryan, /Users/, /tmp, vault paths, fixture sentinels, or note-like names.

MAC: ssh mac roost status succeeded. roost off; lid open; on battery 44%; thermal nominal. No editor-CPU gate or focused probe started (roost inactive, machine on battery with lid open).

PROPOSED FOLLOW-UP: docs:check word-budget failure on develop/validation.md (over 8000) and reference/capture-syntax.md (over 6000) reproduces on the clean tree and is pre-existing.

PROPOSED FOLLOW-UP: retry matched baseline 52934af1 versus final gesture matrices when athena load can stay below 5 for two consecutive matrices; baseline gestures completed but reports were unpublished after the 120-minute load-gate timeout.

[2026-12-02T22:23:50Z · bob-cli-s9.15.1.8.1.3--1] PROPOSED FOLLOW-UP: docs:check word-budget failure — develop/validation.md is over 8000 words and reference/capture-syntax.md is over 6000; reproduces on the clean tree and is pre-existing.

[2026-12-02T22:23:54Z · bob-cli-s9.15.1.8.1.3--1] PROPOSED FOLLOW-UP: retry matched baseline-versus-final gesture matrices — baseline 52934af1 three-scenario matrix completed but reports were unpublished after the 120-minute below-5 load gate timed out before the final matrix; no causal real-app comparison exists yet.

[2026-12-02T22:24:14Z · bob-cli-s9.15.1.8.1.3--1] Verified focused all-enabled probe (19/19 plugins, clean source SHA c929ef4b, fixture 2026-12-02) and published sanitized reports. Matched baseline-versus-final comparison failed after the 52934af1 baseline matrix when the below-5 load gate timed out at 120 minutes; fallback same-SHA two-matrix repeat on c929ef4b published. DISCLOSE: no causal real-app comparison was possible. Mac reachable with roost off, on battery 44%, lid open; no Mac measurement started. Sentinel/privacy scans passed. Artifacts: probe file:explicit:a3755abba9b7d6bd271aff99 file:explicit:1ca96b5baa8e0bcb64033f04; repeat file:explicit:1ba9f40a06ded5ed93c8b51d file:explicit:6fc38ee1deb5c825a7fe8830 file:explicit:c1af717a278236ca994501fd file:explicit:f8206684464bbd386c4a08d5 file:explicit:dfe2df2246807b931e4d80e5 file:explicit:1e440106c322b903b35b9ef0.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.8.1.1](bob-cli-s9.15.1.8.1.1.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-s9.15.1.8.1.2](bob-cli-s9.15.1.8.1.2.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-s9.15.1.8.1.4](bob-cli-s9.15.1.8.1.4.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.3.md) | [bob-cli-s9.15.1.8.1.3](bob-cli-s9.15.1.8.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@c929ef4`](https://github.com/bobs-org/bob-plugins/commit/c929ef4b5859b5a6e38a694f5644a683d7a6de23) | feat(perf): compare gesture matrices across plugin checkouts | [bob-cli-s9.15.1.8.1.3](bob-cli-s9.15.1.8.1.3.md) | 2026-12-02 09:50:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][1] | Need all parent descendant scope and notes | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
