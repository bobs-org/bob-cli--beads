# Bead: bob-cli-s9.15.1.8.1.5.3 — Matched baseline-versus-final gesture matrix

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1.5](bob-cli-s9.15.1.8.1.5.md) / bob-cli-s9.15.1.8.1.5.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Assignee:** `bob-cli-s9.15.1.8.1.5.3` · **Size:** medium
**Created:** 2026-12-03 06:55:53 EST · **Closed:** 2026-12-03 14:16:08 EST
**Plan:** [202612/editor\_acceptance\_parity\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_parity_finish.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:6c106aba902736edac7d6d81 | attached via sase artifact create --bead |
| related | file:explicit:72d89d5eab182356c28cae43 | attached via sase artifact create --bead |
| related | file:explicit:a67efad7874ba845791c6e7b | attached via sase artifact create --bead |
| related | file:explicit:e0b1e873f69dde4870e503ac | attached via sase artifact create --bead |
| related | file:explicit:f022c6fe165afd5855fd18aa | attached via sase artifact create --bead |
| related | file:explicit:f73495d8c35391c98157211e | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

matched-matrix: on the clean final plugin tree, run the focused all-enabled probe and then the matched three-scenario baseline-versus-final gesture matrix in an uncontended host slot. Validate identities and provenance. Publish all six sanitized reports.

## Notes

[2026-12-03T13:27:08Z · bob-cli-s9.15.1.8.1.5.3] MATRIX PREP (run bob-cli-s9.15.1.8.1.5.3, 2026-12-03): final bob-plugins tree e1031d4c clean, build:check ok, bob plugins sync no-op (34 unchanged, deployed builds match). bob-cli 1b566fd65 clean; BOB_BIN from cargo build of this checkout: bob 0.6.0, sha256 bcdd2015ffdad49afa15bdba39a15fec6ca695f9e683778c7760293c029cdb70 (differs from phase .1/.2 788dbfdb: source moved e8c5aa74 -> 1b566fd65 chore/vault-root org allowance). npm ci done (node_modules was absent). Baseline detached worktree /tmp/bmat3/baseline at 52934af1. Fixture date 2026-12-02 (matches sibling phases). Staged monitor tvanjv: focused all-enabled probe (-s all-enabled -r 1 -w 0) to /tmp/bmat3/focused-all-enabled.json, then matched matrix (--plugin-root baseline --compare-plugin-root final) to /tmp/bmat3/matrix/; driver enforces the below-5 load gate (120 min bound) before each matrix (host was 5.63 at stage time, 16 agents running). Follow-up instructions are in the monitor next action.

[2026-12-03T16:03:00Z · bob-cli-s9.15.1.8.1.5.3--1] MATRIX RETRY (run bob-cli-s9.15.1.8.1.5.3, 2026-12-03): staged monitor tvanjv FAILED exit 1 after 2h30m. Focused all-enabled probe OK (19/19 loaded, clean source e1031d4c, metadata-index wait 58099ms, private-copy, zero unsupported). Baseline three-scenario matrix completed but driver publishes atomically so nothing landed in /tmp/bmat3/matrix (empty). Final matrix failed at third-party-only:open_today:steady-state:3 reset: Runtime.evaluate timed out + net::ERR_INTERNET_DISCONNECTED — transient Electron/DevTools flake, not a load-gate timeout (gate passed at 3.46) and not a deterministic baseline incompatibility. No matrix reports to validate or publish. BOB_BIN cache path from prep is gone; retry rebuilds bob-cli 1b566fd65 via cargo build and reruns the full focused probe + matched pair. Bead stays open.

[2026-12-03T19:15:50Z · bob-cli-s9.15.1.8.1.5.3--2] MATRIX COMPLETE (run bob-cli-s9.15.1.8.1.5.3, 2026-12-03): retry monitor exn5tbcgdqxn SUCCEEDED exit 0 in 2h58m (cargo build + focused probe + matched baseline/final pair).

Identities:
- bob-plugins final e1031d4ccf8700b283b7539a46262b673a2805fc clean (dirty false); baseline detached worktree /tmp/bmat3/baseline at 52934af1650fbb01060701047cf6e42ec8239ffd clean.
- bob-cli 1b566fd65944fc8fcb46f2116ebc337c38e04ccd clean.
- BOB_BIN rebuilt via cargo build: bob 0.6.0, sha256 18bb7debaa4f50b7690e880b1a6381af5146bdbd2c0931f462b2d57e3476e692. DIFFERS from prep note (bob 0.6.0 bcdd2015ffdad49afa15bdba39a15fec6ca695f9e683778c7760293c029cdb70 from ws0 target dir); same version and same bob-cli source, different CARGO_TARGET_DIR (retry used gh_bobs-org__bob-cli-ws10-261203_105951 target), so hash change is expected rebuild-path difference, not a source change. Provenance bob sha matches monitor log in both baseline and final reports.
- Obsidian 1.15.1, node v22.14.0, host athena, tool obsidian-perf schema v1, toolSourceSha256 a6caeba1ba45fb1481c853acae919217d33dbc35e2d2c9d1e2121df37dbcb4f5 (matched).
- Fixture date 2026-12-02 (input.effectiveDay), input fingerprint e67fd0cae5d6bb3619a4de1b4b1ace1c0e7d5c9ebfb64daa1e8da933870634e0 matched, profileFixture fingerprint b4543e8514b5cb257d3a924e1bb70d31b40c451a40f85b95d3ccc066e2bb4eb5 matched, dataviewPillsEnabled true matched.

Focused probe (/tmp/bmat3/focused-all-enabled.json, generated 2026-12-03T16:12:12Z, schema v1):
- 19/19 loaded plugins, 19 enabled, versions verified; source SHA e1031d4c clean.
- metadata-index wait 61523ms (untimed, before first gesture); privateCopy true, private temporary root deleted after aggregation; network bubblewrap; privacy all false; unsupported [] (zero); CPU attribution + Long Tasks present.

Matrix validation (/tmp/bmat3/matrix/, all schema v1):
- baseline.json (2026-12-03T17:53:17Z, SHA 52934af1) + final.json (2026-12-03T19:02:15Z, SHA e1031d4c) + comparison.json (2026-12-03T19:02:18Z): 3 scenarios each (all-enabled 19/19, without-metadata-menu-and-copy-chips 19/19, third-party-only 7/7 with walk/close_task/dependency_edit unsupported by design).
- Config matched: measurementRuns 10, warmups 3 per operation; every steady-state summary count=10.
- Managed build hashes reported for 12 plugins; 5 differ baseline->final (bob-chips, bob-command-mode, bob-ledger-tools, bob-navigation-hotkeys, task-status-cycler), 7 identical. Plugin-set difference empty in all scenarios.
- CPU leaf-frame self time + Long Tasks (>50ms exclusive) present in all scenarios (baseline overall 1006/969/98, final 846/826/110 across the three scenarios); provenance + teardown (private temp root deleted after aggregation) present.
- Sentinel/privacy scan: grep over all 7 JSON/MD outputs for home dir, /tmp private roots, PRIVATE_SYNTHETIC_OBSIDIAN_PERF_SENTINEL, fixed profiler sentence fragments, and note text found zero hits; privacy flags all false (no note text/names, no absolute paths, no raw profiles, no errors).

Medians (steady-state, baseline -> final):
- all-enabled: open_today 1558.65->733.80 (-52.92%); walk 405.70->1829.45 (+350.94%); close_task 2116.70->2131.90 (+0.72%); dependency_edit 3161.90->2889.20 (-8.62%); type 35.30->29.65 (-16.01%); switch_note 534.40->456.15 (-14.64%); save 70.30->59.80 (-14.94%).
- without-ablation: open_today 759.55->1282.55 (+68.86%); walk 1659.45->2067 (+24.56%); close_task 2113.90->2157.80 (+2.08%); dependency_edit 2994.15->2532.35 (-15.42%); type 40->30 (-25%); switch_note 470.70->537.65 (+14.22%); save 69.60->65.65 (-5.68%).
- third-party-only: open_today 415.05->97.60 (-76.48%); type 11.15->12.20 (+9.42%); switch_note 1799.30->60 (-96.67%); save 21.75->21.85 (+0.46%).
First-use deltas (largest): all-enabled switch_note 524.30->2603.70 (+396.6%); all-enabled walk 2583.40->7432.10 (+187.69%); third-party switch_note 2399->63.70 (-97.34%); all-enabled open_today 1242->979.70 (-21.12%). Metadata-index wait: all-enabled 153961->57048 (-62.95%); without 157382->63339 (-59.75%); third-party 12145->13398 (+10.32%).
Largest median swing is all-enabled walk +350.94%; largest p95 swing is all-enabled open_today +123.65% (3610.50->8074.90) with high variance throughout (unknown CPU fraction 24-98%). No speedup is inferred from ablation scenarios per comparison disclosure.

Disclosures:
- Final tree includes post-start drift (Root Card, cabinet branches, vault re-root, Gaps series per plan); ablation composition is not a pure editor delta.
- Mac speedup not claimed (Mac best-effort recorded in phase .3).
- First-attempt transient Electron flake (Runtime.evaluate timeout + ERR_INTERNET_DISCONNECTED) did not reproduce on retry.

Published (exactly the six matrix files):
- file:explicit:f022c6fe165afd5855fd18aa (baseline.json)
- file:explicit:72d89d5eab182356c28cae43 (baseline.md)
- file:explicit:e0b1e873f69dde4870e503ac (final.json)
- file:explicit:f73495d8c35391c98157211e (final.md)
- file:explicit:a67efad7874ba845791c6e7b (comparison.json)
- file:explicit:6c106aba902736edac7d6d81 (comparison.md)

[2026-12-03T19:16:08Z · bob-cli-s9.15.1.8.1.5.3--2] Matched matrix verified and closed: focused probe 19/19 clean with metadata-index wait/private-copy/teardown/zero unsupported; six matrix reports validated (matched input/Bob 0.6.0 18bb7dea/Obsidian 1.15.1/fixture 2026-12-02/tool hashes, differing plugin SHAs 52934af1 vs e1031d4c + 5 differing managed builds, 10 samples + 3 warmups, CPU/Long Tasks, provenance/teardown, zero sentinel leakage) and published as file:explicit:f022c6fe165afd5855fd18aa, file:explicit:72d89d5eab182356c28cae43, file:explicit:e0b1e873f69dde4870e503ac, file:explicit:f73495d8c35391c98157211e, file:explicit:a67efad7874ba845791c6e7b, file:explicit:6c106aba902736edac7d6d81; baseline worktree removed; epic-symbols clean.

[2026-12-03T19:47:41Z · bob-cli-s9.15.1.8.1.5.land] LANDING REPORT CORRECTION: audited the published comparison JSON/Markdown. Note #3 correctly lists the medians, but the largest positive p95 change is all-enabled walk: 5605.60 -> 14072.50 ms (+151.04%), not open_today (+123.65%). Unknown CPU fractions range from 24.5% to 98.8% across operation windows. Preserve the mixed results, high variance and post-start drift; no causal editor or Mac speedup is asserted. Artifacts themselves contain the correct numbers.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.8.1.5.1](bob-cli-s9.15.1.8.1.5.1.md) ✓ · ⧖ 2026-12-03
- **Depends on:** [bob-cli-s9.15.1.8.1.5.2](bob-cli-s9.15.1.8.1.5.2.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-s9.15.1.8.1.5.4](bob-cli-s9.15.1.8.1.5.4.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.3.md) | [bob-cli-s9.15.1.8.1.5.3](bob-cli-s9.15.1.8.1.5.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.4][1] | Need prior phase evidence tables and refs for acceptance summary | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][2] | Need the child scope and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md

<!-- sase:referenced-by:end -->
