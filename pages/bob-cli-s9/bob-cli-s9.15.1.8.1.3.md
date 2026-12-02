# Bead: bob-cli-s9.15.1.8.1.3 — Matched real-app gesture comparison and publication

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) / bob-cli-s9.15.1.8.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.md) · **Assignee:** `bob-cli-s9.15.1.8.1.3` · **Size:** medium
**Created:** 2026-12-02 06:51:34 EST
**Plan:** [202612/editor\_acceptance\_real\_app.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_real_app.md)

## Description

real-app-matrix: extend the repeat driver to a matched baseline-versus-final gesture comparison, run the focused probe and the matched three-scenario matrices under the monitor, publish sanitized reports, and attempt the Mac best-effort.

## Notes

[2026-12-02T14:49:03Z · bob-cli-s9.15.1.8.1.3] Driver change: --compare-plugin-root now compares full three-scenario gesture matrices (obsidian-perf-matrix-baseline/final/comparison). Repeat unit tests 11/11. npm run build, npm test (unit+perf), and npm run validate passed. docs:check still fails pre-existing word budgets on develop/validation.md and reference/capture-syntax.md. Launching the focused all-enabled probe then the matched matrices under the monitor (fixture 2026-12-02, baseline 52934af1).

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.8.1.1](bob-cli-s9.15.1.8.1.1.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-s9.15.1.8.1.2](bob-cli-s9.15.1.8.1.2.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-s9.15.1.8.1.4](bob-cli-s9.15.1.8.1.4.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.3.md) | [bob-cli-s9.15.1.8.1.3](bob-cli-s9.15.1.8.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@c929ef4`](https://github.com/bobs-org/bob-plugins/commit/c929ef4b5859b5a6e38a694f5644a683d7a6de23) | feat(perf): compare gesture matrices across plugin checkouts | [bob-cli-s9.15.1.8.1.3](bob-cli-s9.15.1.8.1.3.md) | 2026-12-02 09:50:27 EST |
