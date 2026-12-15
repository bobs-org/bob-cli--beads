# Bead: bob-cli-29.6.2 — Bob Mac Capture close preview to spec, real-bob fixtures, and green macOS CI

[Bead Pages](../README.md) / [bob-cli-29.6](bob-cli-29.6.md) / bob-cli-29.6.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-29.land` · **Assignee:** `bob-cli-29.6.2` · **Size:** medium
**Created:** 2026-09-28 09:06:29 EDT · **Closed:** 2026-09-28 10:10:56 EDT
**Plan:** [202609/pomodoro\_close\_closeout.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/pomodoro_close_closeout.md)

## Description

mac-close-finish: in bob-mac-capture, fix the failing close presentation test, and bring the presentation, card, model, palette mapping, and notifications up to the parent plan's mac-close-preview spec. Regenerate every close fixture from bob-cli built at the close-contract-fixes commit, add the missing fixtures and tests, update the README, and get a green `macOS 26 SwiftPM` CI run.

## Notes

[2026-09-28T14:10:56Z · bob-cli-29.6.2] mac-close-finish landed in bob-mac-capture as 67e1498 (after aa4e156): close card/presentation/model/palette/notifications to spec, every pomodoro-close fixture regenerated from bob-cli ec31329 plus moved/incomplete/no-running/bad-name/batch/parse-link cases, fake-bob wired, README updated. Green macOS 26 SwiftPM run 36433589389 (format lint, build, full swift test, bundle, launch smoke test all pass). No epic-symbol leftovers; bob-cli tree untouched.

## Dependencies

- **Depends on:** [bob-cli-29.6.1](bob-cli-29.6.1.md) ✓ · ⧖ 2026-09-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-29.6.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-29.6.2/README.md) | [bob-cli-29.6.2](bob-cli-29.6.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@aa4e156`](https://github.com/bobs-org/bob-mac-capture/commit/aa4e156e17811ae454d2dbf20eee29bf893c2dc0) | feat(capture): bring Pomodoro close preview to spec with real-bob fixtures | [bob-cli-29.6.2](bob-cli-29.6.2.md) | 2026-09-28 10:02:42 EDT |
| bob-mac-capture | [`bob-mac-capture@67e1498`](https://github.com/bobs-org/bob-mac-capture/commit/67e1498b1dc25014ebe0034dc1daeb7d2a42ea07) | fix(capture): repair close re-presentation wait and batch fixture decode | [bob-cli-29.6.2](bob-cli-29.6.2.md) | 2026-09-28 10:07:21 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-29.6.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-29.6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-29.6.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-29.6.land/README.md

<!-- sase:referenced-by:end -->
