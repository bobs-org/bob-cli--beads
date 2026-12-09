# Bead: bob-cli-vz.4 — KeepStatusStore, the Keep mark view, Settings, and docs (BobMacCapture)

[Bead Pages](../README.md) / [bob-cli-vz](README.md) / bob-cli-vz.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.i4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.i4.md) · **Assignee:** `bob-cli-vz.4` · **Size:** medium
**Created:** 2026-12-08 11:09:01 EST · **Closed:** 2026-12-09 02:13:47 EST
**Plan:** [202612/capture\_panel\_keep\_mark.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_keep_mark.md)

## Description

mac-mark: the presence-gated store, the title-row mark view and design renders, Settings diagnostic, docs, and the optional decision record.

## Notes

[2026-12-08T19:38:56Z · bob-cli-vz.4--3] PROPOSED FOLLOW-UP: Make the clean-base mac-capture docs strict build account for the copy-task-text page. Reproduced from baseline de1b652684a429250a94d6cee19b7b5d0ae9c8c5: strict Zensical build reports reference/mac-capture/index.md:19 linking copy-task-text.md where the baseline page is absent. ANSI escape sequences split the filename in the captured log, so stripping ANSI confirms the missing-page failure.

[2026-12-09T07:13:47Z · bob-cli-vz.4--e] Verified final bob-mac-capture master SHA 3ab49ed962c684e93a08b705fabbada8cf47dc67. Full verifier passed current just docs-check, athena just portable-check, Mac bundle and test typecheck, and Scripts/macos-ci-check; exact-SHA GitHub CI run 48238530093 passed: https://github.com/bobs-org/bob-mac-capture/actions/runs/48238530093. Downloaded run 48238530093 render-fixtures (1,107 PNGs) and inspected fresh, stale, and sign-in Keep-mark renders across light/dark, narrow/wide, and walk-mark combinations; marks are legible and non-overlapping. sase bead epic-symbols bob-cli-vz.4 reported no symbols. Closed only this phase; parent epic remains open.

## Dependencies

- **Depends on:** [bob-cli-vz.3](bob-cli-vz.3.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.4.md) | [bob-cli-vz.4](bob-cli-vz.4.md) | 9 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@7418f43`](https://github.com/bobs-org/bob-mac-capture/commit/7418f43ab4fc2cbdc3076ea02fc216e5b3fbf3d1) | feat(mac-capture): add Keep status store and title-row mark | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 13:59:22 EST |
| bob-mac-capture | [`bob-mac-capture@d40eb22`](https://github.com/bobs-org/bob-mac-capture/commit/d40eb224b8b0425a1338a6ce2247cb62b6d2523e) | fix(capture): handle copy follow-ups in task ID prompt | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 14:19:29 EST |
| bob-mac-capture | [`bob-mac-capture@412c04b`](https://github.com/bobs-org/bob-mac-capture/commit/412c04b59e329e3a4162fa7c45e0db345a559f4d) | test(mac-capture): fix picker context argument order | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 15:02:29 EST |
| bob-mac-capture | [`bob-mac-capture@4a40773`](https://github.com/bobs-org/bob-mac-capture/commit/4a407736d3eb59beeafb6590b84adbc04b5a8a4d) | fix(mac-capture): clear stale Keep status after unchanged refresh | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 17:25:55 EST |
| bob-mac-capture | [`bob-mac-capture@aa85a09`](https://github.com/bobs-org/bob-mac-capture/commit/aa85a096421f09aa289781d0272f7db4d1c530f7) | test(capture): select idless move row in copy intent test | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 19:11:35 EST |
| bob-mac-capture | [`bob-mac-capture@35735dd`](https://github.com/bobs-org/bob-mac-capture/commit/35735dd420486329b87e6512893159affe4dde11) | test(capture): select idless move row after card opens | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 19:54:33 EST |
| bob-mac-capture | [`bob-mac-capture@d749495`](https://github.com/bobs-org/bob-mac-capture/commit/d7494956143743d433e1f88001cb05c6896cfb3a) | test(capture): await compatibility probe in pull-in test | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 21:43:51 EST |
| bob-mac-capture | [`bob-mac-capture@5af3e78`](https://github.com/bobs-org/bob-mac-capture/commit/5af3e78d14d30ffce538abf536cf23d35e2291a9) | test(capture): stabilize relation rewrite timeout test | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 23:17:19 EST |
| bob-mac-capture | [`bob-mac-capture@3ab49ed`](https://github.com/bobs-org/bob-mac-capture/commit/3ab49ed962c684e93a08b705fabbada8cf47dc67) | test(capture): make relation label race test deterministic | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-09 00:46:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vz.4--1][1] | Need the phase scope, design, and prior notes before completing verification | 1 |
| read-by | [agent:bob-cli-vz.4--4][1] | Verify phase proposals and remaining work before completing its gates | 1 |
| read-by | [agent:bob-cli-vz.4--6][1] | Review epic scope, current status, and existing verification notes before closing the completed phase | 1 |
| read-by | [agent:bob-cli-vz.land--1][2] | closeout: phase audit | 1 |
| read-by | [agent:bob-cli-vz.land--2][2] | closeout verification phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.land.md

<!-- sase:referenced-by:end -->
