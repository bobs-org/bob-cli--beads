# Bead: bob-cli-2p.5 — Bob Mac Capture support for named starts

[Bead Pages](../README.md) / [bob-cli-2p](README.md) / bob-cli-2p.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.36.w0` · **Assignee:** `bob-cli-2p.5` · **Size:** medium
**Created:** 2026-09-29 19:17:57 EDT · **Closed:** 2026-09-29 20:43:33 EDT
**Plan:** [202609/named\_pomodoro\_start.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/named_pomodoro_start.md)

## Description

mac: add the `pomodoro_start_name` completion rows (planned, next up, new, again, name it, running) with accept announcements. Add a calm incomplete state for `=#`, a New badge and a `#name` teaching hint on the start card, and real-bob fixtures, tests, and README. Verify with a green macOS CI run.

## Notes

[2026-09-30T00:43:33Z · bob-cli-2p.5--1] macOS CI run 36651453204 green (completed/success, 2m59s) on bob-mac-capture named-start commit: build, test, lint, bundle, launch smoke, install/reinstall all pass; no epic-symbol leftovers

## Dependencies

- **Depends on:** [bob-cli-2p.1](bob-cli-2p.1.md) ✓ · ⧖ 2026-09-29
- **Depends on:** [bob-cli-2p.2](bob-cli-2p.2.md) ✓ · ⧖ 2026-09-29
- **Depends on:** [bob-cli-2p.3](bob-cli-2p.3.md) ✓ · ⧖ 2026-09-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-2p.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2p.5/README.md) | [bob-cli-2p.5](bob-cli-2p.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@219983f`](https://github.com/bobs-org/bob-mac-capture/commit/219983f66548995143da215cd81da4b4f7b3c122) | feat(capture): named pomodoro starts with =\<X\>#name | [bob-cli-2p.5](bob-cli-2p.5.md) | 2026-09-29 20:40:15 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2p.5][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2p.5/README.md

<!-- sase:referenced-by:end -->
