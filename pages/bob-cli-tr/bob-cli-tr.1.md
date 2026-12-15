# Bead: bob-cli-tr.1 — bob emits day\_span.start\_now

[Bead Pages](../README.md) / [bob-cli-tr](README.md) / bob-cli-tr.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jh](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jh.md) · **Assignee:** `bob-cli-tr.1` · **Size:** medium
**Created:** 2026-12-03 09:45:49 EST · **Closed:** 2026-12-03 10:44:02 EST
**Plan:** [202612/capture\_gap\_ribbon.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_gap_ribbon.md)

## Description

bob-start-now: add the additive, today-only, open-gap-only `day_span.start_now` step table to `capture-pomodoros --tasks`. Compute it from the bare-`=` writer's own start resolution and the Gap Time engine. Prove it with a `BOB_NOW` end-to-end test against a real `bob capture '='`. Document the contract and copy deck in docs/gap-time.md.

## Notes

[2026-12-03T15:43:49Z · bob-cli-tr.1] PROPOSED FOLLOW-UP: Pre-existing clippy collapsible_if failures in pomodoro_close.rs:368,385 and clip_placement.rs:489 reproduce identically on clean base (HEAD 2cd09bff) and block just lint; triage as task bead -r Recording pre-existing lint failure found during phase verification

[2026-12-03T15:44:02Z · bob-cli-tr.1] Implemented day_span.start_now: shared bare_start_interval_with helper used by writer and projection, start_now.rs steps with engine-exact gap delta, schema additive field, docs/gap-time.md contract+copy deck+Agenda, unit tests (ceil, +0m, 23:59 cap, MEET overlap, MEET clamp, running/past absent) and BOB_NOW e2e proving ribbon promises what = writes and gaps match at start. Verified: lib day_span::start_now 6 pass, e2e start_now pass, pomodoros_agenda open-gap golden updated additively (others byte-identical), docs-check pass, fmt pass, clippy new code clean (3 pre-existing collapsible_if in untouched files recorded as follow-up). Lane bench open_gap fixture 20-run same-target warm: after median 205.3ms p95 220.2ms vs base median 218.6ms p95 232.8ms (-6%, no 20% regression). Agenda lane, no new vault reads or refresh trigger. Human output unchanged.

## Dependencies

- **Blocks:** [bob-cli-tr.3](bob-cli-tr.3.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tr.4](bob-cli-tr.4.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tr.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.1/README.md) | [bob-cli-tr.1](bob-cli-tr.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`93ffd7a`](https://github.com/bobs-org/bob-cli/commit/93ffd7ad392bbc6be48ef32f58853bca6c2335cc) | feat(capture): emit day\_span.start\_now projection for bare = starts | [bob-cli-tr.1](bob-cli-tr.1.md) | 2026-12-03 10:45:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tr.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-tr.4][2] | record-design needs to know what start_now docs phase 1 already wrote | 1 |
| read-by | [agent:bob-cli-tr.land--1][3] | Reread children before epic close | 2 |
| read-by | [agent:bob-cli-ts.1--1][4] | Need the prior clean-base reproduction note for these clippy failures | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.1.md

<!-- sase:referenced-by:end -->
