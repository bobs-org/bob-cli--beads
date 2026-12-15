# Bead: bob-cli-sa.3 — The atomic -0 / -- grammar switch

[Bead Pages](../README.md) / [bob-cli-sa](README.md) / bob-cli-sa.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6x.linker.w0` · **Assignee:** `bob-cli-sa.3` · **Size:** medium
**Created:** 2026-11-30 12:36:39 EST · **Closed:** 2026-11-30 18:41:55 EST
**Plan:** [202611/cabinet\_minus\_zero\_dash\_ladder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_minus_zero_dash_ladder.md)

## Description

minus-switch: make `-` always arm, add `-0`, return `_` to Vim, drive `--` through the resolver with the preview promise, wire both previews, update tooltips, commands, unit and e2e key sequences, then run the gates and deploy.

## Notes

[2026-11-30T19:31:19Z · bob-cli-sa.3] PROPOSED FOLLOW-UP: Refresh generated docs/reference/glossary.md — npm run docs:check reached lint successfully but found generated drift at clean bob-cli docs checkout 94dcc0dc; bob-cli-sa.5 owns glossary and generated docs.

[2026-11-30T20:00:37Z · bob-cli-sa.3--1] PROPOSED FOLLOW-UP: Recheck the editor update CPU gate under a representative load — `npm test` failed only at `scripts/test-editor-update-cpu-performance.cjs` (typing best 2.60 ms/op vs 2.5 ms); `npm run test:perf` on clean base `0e41ceee` reproduced the same failure (2.64 ms/op vs 2.5 ms). Existing task `bob-cli-s9.13.1.2` tracks this gate.

[2026-11-30T23:41:55Z · bob-cli-sa.3--6] Completed the -0 / -- grammar switch in bob-navigation-hotkeys; focused cabinet regressions passed (133/133), real Obsidian acceptance passed all 170 mandatory checks with 86 screenshots visually reviewed and marked pass, targeted approved force sync replaced the abandoned v2.108.1 deployment with checkout f7a7892, and a final full bob plugins sync reported all 34 managed files unchanged. Epic symbol check reports no remaining entries. Existing follow-ups record docs glossary drift (bob-cli-sa.5) and the clean-base CPU gate failure (bob-cli-s9.13.1.2).

[2026-11-30T23:43:01Z · bob-cli-sa.3--6] PROPOSED FOLLOW-UP: Remove tracked files from the bob-emoji vault plugin folder and ignore that folder — final bob plugins sync reported tracked files under .obsidian/plugins/bob-emoji, so deploys can remain outside vault Git.

## Dependencies

- **Depends on:** [bob-cli-sa.2](bob-cli-sa.2.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sa.4](bob-cli-sa.4.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sa.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sa.3.md) | [bob-cli-sa.3](bob-cli-sa.3.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@0e41cee`](https://github.com/bobs-org/bob-plugins/commit/0e41ceee9bc1e5f0cb912b4492eef61746a09aa8) | feat(cabinets): switch property-card cabinet keys to -0 and -- | [bob-cli-sa.3](bob-cli-sa.3.md) | 2026-11-30 14:34:33 EST |
| bob-plugins | [`bob-plugins@335e444`](https://github.com/bobs-org/bob-plugins/commit/335e444c21d7b92dc16d195b768df6edaf36840f) | fix(cabinets): harden picker layout and settled ladder state | [bob-cli-sa.3](bob-cli-sa.3.md) | 2026-11-30 15:03:31 EST |
| bob-plugins | [`bob-plugins@f7a7892`](https://github.com/bobs-org/bob-plugins/commit/f7a7892879e3b1fd2c10305ca9cc59d298eb8816) | test(cabinets): ignore hidden footer keys in viewport probe | [bob-cli-sa.3](bob-cli-sa.3.md) | 2026-11-30 15:19:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sa.3--1][1] | Need the phase scope, prior notes, and design file before continuing acceptance fixes | 1 |
| read-by | [agent:bob-cli-sa.3--2][1] | Confirm the assigned phase remains in progress while the acceptance rerun is staged | 1 |
| read-by | [agent:bob-cli-sa.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-sr.10][3] | Check whether the existing generated-doc drift follow-up already tracks this stale check failure. | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sa.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.10/README.md

<!-- sase:referenced-by:end -->
