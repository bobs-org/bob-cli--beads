# Bead: bob-cli-tr.3 — Paint the start-now projection

[Bead Pages](../README.md) / [bob-cli-tr](README.md) / bob-cli-tr.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jh](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jh.md) · **Assignee:** `bob-cli-tr.3` · **Size:** medium
**Created:** 2026-12-03 09:45:49 EST · **Closed:** 2026-12-03 13:56:21 EST
**Plan:** [202612/capture\_gap\_ribbon.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_gap_ribbon.md)

## Description

mac-start-now: decode `day_span.start_now` tolerantly and select the step by the live wall minute. Paint `= now +27m → 2h 02m` with a ViewThatFits ladder, and extend the compact, help, and accessibility text. Keep the older-bob fallback. Generate the fixture from real bob output and review the CI render PNGs.

## Notes

[2026-12-03T18:56:21Z · bob-cli-tr.3--4] Verified fixture presence, portable-check, docs-check, Mac scratch typecheck, and exact-SHA macOS CI green on 87f0b434473b80d0124a887ff7f03e8747ffc571 (run 47172769632). Inspected all 34 day-ribbon render-fixtures PNGs across light/dark, sizes, and available high-contrast variants; no visual issues. epic-symbols returned no remaining entries.

## Dependencies

- **Depends on:** [bob-cli-tr.1](bob-cli-tr.1.md) ✓ · ⧖ 2026-12-03
- **Depends on:** [bob-cli-tr.2](bob-cli-tr.2.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tr.4](bob-cli-tr.4.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.3.md) | [bob-cli-tr.3](bob-cli-tr.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@2cf367d`](https://github.com/bobs-org/bob-mac-capture/commit/2cf367df99f10ad7625d07fb1e9e9b3f8ae8b6d8) | feat(mac-capture): show Bob start-now gap cost | [bob-cli-tr.3](bob-cli-tr.3.md) | 2026-12-03 11:31:18 EST |
| bob-mac-capture | [`bob-mac-capture@1dad917`](https://github.com/bobs-org/bob-mac-capture/commit/1dad917cf3df8c18a0d8fa6a5b861fbf5071522f) | test(capture): add generated start-now agenda fixture | [bob-cli-tr.3](bob-cli-tr.3.md) | 2026-12-03 12:16:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tr.3--1][1] | Need the phase scope, design file, and prior notes before repairing failed verification | 1 |
| read-by | [agent:bob-cli-tr.4][2] | record-design needs to know what start-now painting actually landed | 1 |
| read-by | [agent:bob-cli-tr.land--1][3] | Reread children before epic close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.land.md

<!-- sase:referenced-by:end -->
