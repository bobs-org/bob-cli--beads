# Bead: bob-cli-s8.4 — bob-cli: span metric kind (gaps, coverage), day\_spans JSON, and the open-past-row lint

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.4` · **Size:** large
**Created:** 2026-11-30 04:07:07 EST · **Closed:** 2026-11-30 18:13:03 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

## Description

stats-gap-time: index open timed rows, add the span kind with gaps and coverage built-ins plus gap-size and hour parts, emit bounded per-day day_spans and a window gap_time summary, and lint forgotten open rows.

## Notes

[2026-11-30T23:03:01Z · bob-cli-s8.4] Stats Gap Time implemented in bob-cli (phase bob-cli-s8.4). Clock-independent gaps/coverage, bounded day_spans JSON, complete-window gap_time, and open-past health. Default overview, closed-session list, existing metric values, and CSV layout preserved. Builtins `gaps` and `coverage` appended after `sessions`.

Verification (this tree, rustfmt applied):
- cargo test --lib native::stats: 248 passed
- cargo test --lib native::day_span: 36 passed
- cargo test --test cli stats: 40 passed (including span_vault S-vector, clock-lens agreement, CSV empty clock, open_past human warning, default overview omit)
- just docs-gen ran; glossary regen reverted as unrelated. docs/stats.md, docs/gap-time.md Stats surface, docs/reference/configuration.md and json-outputs.md updated under the 6000-word budget.

Live-vault performance (apollo, nproc=16, BOB_MAX_THREADS=unset, pinned BOB_NOW='2026-10-11 12:00:00', NO_COLOR=1, BOB_DIR=~/bob). Cold separate; warm = median of nine interleaved runs. Baseline rebuilt from clean HEAD f44863a0 (SHA-256 1d17619a3f9f317ebed1791d2881e010ef26bcbfa3124da5a1754c3dfe655d2e, 91,222,960 bytes). Final release (SHA-256 6653ddc53e76de86955d06893ff4363b464c19efb87e188f0dfb990fcaffe034, 91,668,264 bytes). Loadavg before 6.80 9.88 8.63; after 7.31 9.82 8.64.
- overview `bob stats -f json`: cold 460.26→383.65 ms; warm median 368.79→404.96 ms (min–max old 336.16–414.39, new 369.52–431.07); overhead +9.81% (within 10%).
- all metrics `bob stats show -a -f json -r 4w`: cold 429.93→444.20 ms; warm median 431.02→414.41 ms (min–max old 376.33–500.97, new 377.75–807.90); overhead −3.85%. One new-binary 807.90 ms warm sample is an outlier under load; median still faster than base.
- Existing metric values agree after stripping additive `gap_time`, `day_spans`, `day_spans_truncated`, `open_past_pomodoros`/`open_past_pomodoro_rows`, `open_past_pomodoro` warnings, and the `gaps`/`coverage` series. Overview metric ids unchanged: created, done, net, review_closed, reviewed, worked.

Land/downstream: regenerate bob-plugins `scripts/fixtures/stats/canonical.json`. Do not edit plugins in this phase.

PROPOSED FOLLOW-UP: unused BTreeSet import in src/native/task_dependencies/moved_tests.rs:11 — `just lint`/`just check` fail with `-D unused` on clean HEAD f44863a0 (introduced by a5493a3a feat(task-deps): add frozen MOVED line parser). Reproduces without this phase's files; do not block bob-cli-s8.4 on it.

PROPOSED FOLLOW-UP: docs/reference/mac-capture/capture-panel.md word budget 6010/6000 — mounted from bob-mac-capture:docs/capture-panel.md and not in bob-cli HEAD. `just docs-check` remains over budget after this phase's configuration.md and json-outputs.md were trimmed under 6000.

[2026-11-30T23:13:03Z · bob-cli-s8.4--1] just check failed only on the pre-existing unused BTreeSet import in src/native/task_dependencies/moved_tests.rs:11 (clippy -D unused; reproduces on clean HEAD f44863a0 / a5493a3a). No phase stats/docs/tests/fmt failure.

Tests: 248 native::stats, 36 native::day_span, 40 CLI stats. rustfmt clean. Builtins gaps/coverage after sessions. Default overview, closed-session list, existing metric values, and CSV layout unchanged.

Apollo live-vault vs HEAD f44863a0 (16 threads, BOB_NOW='2026-10-11 12:00:00', BOB_DIR=~/bob, nine interleaved warm runs): overview `bob stats -f json` 368.79→404.96 ms (+9.81%); all-metrics `bob stats show -a -f json -r 4w` 431.02→414.41 ms (−3.85%). Existing metric values agree after stripping additive gap_time, day_spans, open_past. Land/downstream: regenerate bob-plugins scripts/fixtures/stats/canonical.json.

## Dependencies

- **Depends on:** [bob-cli-s8.3](bob-cli-s8.3.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.6](bob-cli-s8.6.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.7](bob-cli-s8.7.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.4.md) | [bob-cli-s8.4](bob-cli-s8.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0eef605`](https://github.com/bobs-org/bob-cli/commit/0eef6055f3509e2c5e01e0e105d5db8681e06df8) | feat(stats): report Gap Time, day spans, and open-past health | [bob-cli-s8.4](bob-cli-s8.4.md) | 2026-11-30 18:04:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
