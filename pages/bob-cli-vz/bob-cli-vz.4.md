# Bead: bob-cli-vz.4 — KeepStatusStore, the Keep mark view, Settings, and docs (BobMacCapture)

[Bead Pages](../README.md) / [bob-cli-vz](README.md) / bob-cli-vz.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.i4` · **Assignee:** `bob-cli-vz.4` · **Size:** medium
**Created:** 2026-12-08 11:09:01 EST · **Closed:** 2026-12-09 02:13:47 EST
**Plan:** [202612/capture\_panel\_keep\_mark.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_keep_mark.md)

## Description

mac-mark: the presence-gated store, the title-row mark view and design renders, Settings diagnostic, docs, and the optional decision record.

## Notes

[2026-12-08T19:38:56Z · bob-cli-vz.4--3] PROPOSED FOLLOW-UP: Make the clean-base mac-capture docs strict build account for the copy-task-text page. Reproduced from baseline de1b652684a429250a94d6cee19b7b5d0ae9c8c5: strict Zensical build reports reference/mac-capture/index.md:19 linking copy-task-text.md where the baseline page is absent. ANSI escape sequences split the filename in the captured log, so stripping ANSI confirms the missing-page failure.

[2026-12-09T07:13:47Z · bob-cli-vz.4--e] Verified final bob-mac-capture master SHA 3ab49ed962c684e93a08b705fabbada8cf47dc67. Full verifier passed current just docs-check, athena just portable-check, Mac bundle and test typecheck, and Scripts/macos-ci-check; exact-SHA GitHub CI run 48238530093 passed: https://github.com/bobs-org/bob-mac-capture/actions/runs/48238530093. Downloaded run 48238530093 render-fixtures (1,107 PNGs) and inspected fresh, stale, and sign-in Keep-mark renders across light/dark, narrow/wide, and walk-mark combinations; marks are legible and non-overlapping. sase bead epic-symbols bob-cli-vz.4 reported no symbols. Closed only this phase; parent epic remains open.

## Dependencies

- **Depends on:** [bob-cli-vz.3](bob-cli-vz.3.md) ✓ · ⧖ 2026-12-08

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vz.4--1][1] | Need the phase scope, design, and prior notes before completing verification | 1 |
| read-by | [agent:bob-cli-vz.4--4][1] | Verify phase proposals and remaining work before completing its gates | 1 |
| read-by | [agent:bob-cli-vz.4--6][1] | Review epic scope, current status, and existing verification notes before closing the completed phase | 1 |
| read-by | [agent:bob-cli-vz.land--1][2] | closeout: phase audit | 1 |
| read-by | [agent:bob-cli-vz.land--2][2] | closeout verification phases | 1 |
| read-by | [agent:bob-cli-vz.land--3][2] | audit phase commits for closeout note | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vz.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vz.land.md

<!-- sase:referenced-by:end -->
