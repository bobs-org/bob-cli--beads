# Bead: bob-cli-s9.14.1.7 — Verify and measure the complete background-work change

[Bead Pages](../README.md) / [bob-cli-s9.14.1](bob-cli-s9.14.1.md) / bob-cli-s9.14.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) · **Assignee:** `bob-cli-s9.14.1.7` · **Size:** medium
**Created:** 2026-12-01 16:48:41 EST · **Closed:** 2026-12-02 04:12:51 EST
**Plan:** [202612/plugin\_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:0394f99c8b89e9b1ec1d997b | attached via sase artifact create --bead |
| related | file:explicit:0559841eb81f2f1827dc1de1 | attached via sase artifact create --bead |
| related | file:explicit:0bd10d85759fa74641c3aa55 | attached via sase artifact create --bead |
| related | file:explicit:597c36758d8ad7554083882a | attached via sase artifact create --bead |
| related | file:explicit:7f7ae3f3eba45afadaa68537 | attached via sase artifact create --bead |
| related | file:explicit:91e9a3c17d03e4007e54d76d | attached via sase artifact create --bead |
| related | file:explicit:b2c896523056da861218624e | attached via sase artifact create --bead |
| related | file:explicit:d8a6346ebaffed387b073e68 | attached via sase artifact create --bead |

<!-- sase:links:end -->

## Description

background-acceptance: compare matched baseline and final profiles, enforce operation budgets, run package and real-Obsidian gates, deploy, and prepare evidence for the child epic land agent.

## Notes

[2026-12-02T07:52:37Z · bob-cli-s9.14.1.7] CHECKPOINT: Implementation landed (plugin-root/compare-plugin-root, minute-ticker unit membership, serial 5ms CPU budgets for cached config + burst-lane coalesce). npm test 11025 unit + 44 perf after npm install; npm run validate passed. docs:check lint warning on develop/validation.md 8866>8000 is pre-existing. BOB_CLI_DIR docs:check rewrites bob-cli docs/reference/glossary.md on a clean tree (restore, do not commit). Baseline worktree /tmp/bob-plugins-baseline-e192201 at e19220198b0eb22c0249e15c070093ab54e7f2d4. Remaining: isolated smoke, matched 5+5 background profile, all-enabled 10/3 gestures, bob plugins sync, post-sync smoke, sanitized artifacts, epic-symbols, close this phase only.

[2026-12-02T07:52:41Z · bob-cli-s9.14.1.7] PROPOSED FOLLOW-UP: bob-plugins `BOB_CLI_DIR=<bob-cli> npm run docs:check` runs `just docs-gen` and rewrites bob-cli docs/reference/glossary.md Task Merge dependents wording on an otherwise clean bob-cli tree; restore the glossary and do not treat it as this phase's docs change.

[2026-12-02T09:12:27Z · bob-cli-s9.14.1.7--1] PROPOSED FOLLOW-UP: Isolated and deployed `npm run smoke:obsidian` fail with `owned Obsidian process exited while waiting for the fixture vault window` on current HEAD a6fad5cd and identically on clean baseline e192201 (same selectOwnedTarget stack); matched 5+5 profiler and all-enabled gesture launches succeeded. No smoke JSON was written.

[2026-12-02T09:12:32Z · bob-cli-s9.14.1.7--1] PROPOSED FOLLOW-UP: Matched 5+5 idle longTaskCount median 10→27 (+170%) and longTaskTotalMs 1133→3129 (+176%) at fixture 2026-12-02 while idleCpu:bob-ledger-tools fell 40.22%; remaining live long-task hotspot for land/follow-up.

[2026-12-02T09:12:51Z · bob-cli-s9.14.1.7--1] Verified background-acceptance on plugins a6fad5cd vs reconstructed baseline e192201 (fixture 2026-12-02, Obsidian 1.15.1, Bob 0.6.0). npm test 11025 unit + 44 perf; npm run validate passed. Matched 5+5 background medians: coldStartupMs 1446→1500 (+3.73%), startupCpuSelfTimeMs 4996.205→5063.180 (+1.34%), idleCpu:bob-ledger-tools 27138.854→16224.298 (-40.22%), idleCpu:bob-command-mode 11.774→0, longTaskCount 10→27 (follow-up). All-enabled gestures 10/3 medians/p95: open_today 129.40/6620.20, walk 2808.40/11523.20, close_task 2121.65/2751.20, type 20.15/24.00. bob plugins sync: 0 copied, 34 unchanged. Isolated and deployed smoke failed identically on clean baseline e192201 (PROPOSED FOLLOW-UP). Artifacts: file:explicit:d8a6346ebaffed387b073e68 comparison JSON, file:explicit:0559841eb81f2f1827dc1de1 MD, file:explicit:7f7ae3f3eba45afadaa68537 baseline JSON, file:explicit:0394f99c8b89e9b1ec1d997b MD, file:explicit:0bd10d85759fa74641c3aa55 final JSON, file:explicit:597c36758d8ad7554083882a MD, file:explicit:b2c896523056da861218624e gestures JSON, file:explicit:91e9a3c17d03e4007e54d76d MD. epic-symbols none. Bundle ceilings unchanged.

## References

- file:explicit:d8a6346ebaffed387b073e68
- file:explicit:0559841eb81f2f1827dc1de1
- file:explicit:7f7ae3f3eba45afadaa68537
- file:explicit:0394f99c8b89e9b1ec1d997b
- file:explicit:0bd10d85759fa74641c3aa55
- file:explicit:597c36758d8ad7554083882a
- file:explicit:b2c896523056da861218624e
- file:explicit:91e9a3c17d03e4007e54d76d

## Dependencies

- **Depends on:** [bob-cli-s9.14.1.6](bob-cli-s9.14.1.6.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.14.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.7.md) | [bob-cli-s9.14.1.7](bob-cli-s9.14.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@a6fad5c`](https://github.com/bobs-org/bob-plugins/commit/a6fad5cd8017033474eb41d7ea7f6c7d078cfb56) | test(plugins): match background profiles and enforce CPU budgets | [bob-cli-s9.14.1.7](bob-cli-s9.14.1.7.md) | 2026-12-02 02:53:49 EST |
