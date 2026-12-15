# Bead: bob-cli-4i.6 — Open the Complete picker on \`!\` with Today first

[Bead Pages](../README.md) / [bob-cli-4i](README.md) / bob-cli-4i.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.5a` · **Assignee:** `bob-cli-4i.6` · **Size:** medium
**Created:** 2026-10-05 15:13:24 EDT · **Closed:** 2026-10-05 17:49:00 EDT
**Plan:** [202610/bang\_task\_complete.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/bang_task_complete.md)

## Description

mac_picker: in bob-mac-capture, add the `.taskComplete` picker source and need. Add a TaskCompletePickerIndex with per-Pomodoro Today sections, then In Progress, Next, and per-note sections, and Today-then-All sections while filtering. Rows show disabled reasons and a 🍅 session count. Return inserts, Shift-Return inserts and starts the next `!`, Command-Return completes; Bob's continuation keys apply. The Add block ID flow splices `complete_replacement`. Tests, design render, README, green macOS CI.

## Notes

[2026-10-05T21:49:00Z · bob-cli-4i.6--4] macOS CI run 37377667968 green on bob-mac-capture commit 6cc8552 (fix: route plain [ to Complete picker continuation); no leftover --epic-symbol entries

## Dependencies

- **Depends on:** [bob-cli-4i.3](bob-cli-4i.3.md) ✓ · ⧖ 2026-10-05
- **Depends on:** [bob-cli-4i.5](bob-cli-4i.5.md) ✓ · ⧖ 2026-10-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-4i.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-4i.6/README.md) | [bob-cli-4i.6](bob-cli-4i.6.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@57220a2`](https://github.com/bobs-org/bob-mac-capture/commit/57220a252165d906a41f87aa95a8b14bdcf51eff) | feat(capture): open the Complete picker on ! | [bob-cli-4i.6](bob-cli-4i.6.md) | 2026-10-05 17:05:04 EDT |
| bob-mac-capture | [`bob-mac-capture@6940c93`](https://github.com/bobs-org/bob-mac-capture/commit/6940c93a253a5766ab9c45baf1a08c1a7fb1d886) | fix(capture): use entry sessions for Complete picker badge | [bob-cli-4i.6](bob-cli-4i.6.md) | 2026-10-05 17:36:35 EDT |
| bob-mac-capture | [`bob-mac-capture@6cc8552`](https://github.com/bobs-org/bob-mac-capture/commit/6cc8552abba5f6943055f8efa31e38d2331cc541) | fix(capture): route plain \[ to Complete picker continuation | [bob-cli-4i.6](bob-cli-4i.6.md) | 2026-10-05 17:42:38 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-4i.6][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-4i.6--2][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-4i.6--3][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4i.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4i.6.md

<!-- sase:referenced-by:end -->
