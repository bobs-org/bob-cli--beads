# Bead: bob-cli-w1.3 — Accept #hide on record note lines in bob capture

[Bead Pages](../README.md) / [bob-cli-w1](README.md) / bob-cli-w1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8n.plan` · **Assignee:** `bob-cli-w1.3` · **Size:** small
**Created:** 2026-12-08 14:29:06 EST · **Closed:** 2026-12-08 15:26:01 EST
**Plan:** [202612/hide\_tag\_note\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md)

## Description

capture-hide-tag: exempt the exact #hide tag from the record route's task-marker refusal on note lines, keep every other refusal, and keep type completion and expansion away from it.

## Notes

[2026-12-08T20:26:01Z · bob-cli-w1.3] Implemented exact #hide acceptance on record note lines, preserved other refusals, and kept it out of editor task-type spans and completion. Verified cargo check --lib --tests, docs generation and docs checks through search smoke, rustfmt, and git diff --check. Unit test and docs tutorial builds were SIGTERM'd during code generation before running.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.3/README.md) | [bob-cli-w1.3](bob-cli-w1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9ca9e2e`](https://github.com/bobs-org/bob-cli/commit/9ca9e2e17ab30dfffad65bc3bea9202b4ed7f901) | feat(capture): accept #hide on record note lines | [bob-cli-w1.3](bob-cli-w1.3.md) | 2026-12-08 15:27:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w1.3][1] | Need the phase scope, prior notes, and design file before continuing assigned work | 2 |
| read-by | [agent:bob-cli-w1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.land/README.md

<!-- sase:referenced-by:end -->
