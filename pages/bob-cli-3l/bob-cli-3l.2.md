# Bead: bob-cli-3l.2 — Bob Mac Capture decoding, fixtures, and docs

[Bead Pages](../README.md) / [bob-cli-3l](README.md) / bob-cli-3l.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.47` · **Assignee:** `bob-cli-3l.2` · **Size:** small
**Created:** 2026-10-02 15:17:49 EDT · **Closed:** 2026-10-02 15:53:57 EDT
**Plan:** [202610/unnumbered\_close\_log\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/unnumbered_close_log_bullets.md)

## Description

mac: decode an absent `log[].index` as nil, add real-bob parse and preview fixtures plus tests for unnumbered bullets, and rewrite the README's Work Log bullet contract and syntax text; no grammar logic moves into Swift.

## Notes

[2026-10-02T19:53:57Z · bob-cli-3l.2] mac phase done in bob-mac-capture checkout: PomodoroCloseLogEntry.index is Int? (missing decodes nil); 4 real-bob fixtures (parse positional/unresolved/mixed + dry-run preview with typed_work_log on both worked rows) with fake-bob branches; 5 CaptureCore + 2 panel-model tests; README Work Log contract/syntax rewritten and hint fixed to inline =x 2 form. No Swift toolchain on host so macOS CI is the gate; verified compile-safety by grep (no prod code reads .index), fixture validity, fake-bob dispatch runs, and every new test assertion against real-bob JSON. epic-symbols clean.

## Dependencies

- **Depends on:** [bob-cli-3l.1](bob-cli-3l.1.md) ✓ · ⧖ 2026-10-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-3l.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3l.2/README.md) | [bob-cli-3l.2](bob-cli-3l.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@68ed00d`](https://github.com/bobs-org/bob-mac-capture/commit/68ed00db214eeac5b75716887f982d00cad397fa) | feat(mac): decode absent log index as nil with unnumbered-bullet fixtures and docs | [bob-cli-3l.2](bob-cli-3l.2.md) | 2026-10-02 15:56:33 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-3l.2][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3l.2/README.md

<!-- sase:referenced-by:end -->
