# Bead: bob-cli-s3.3 — \`%f\` and \`%f0\` fresh capture

[Bead Pages](../README.md) / [bob-cli-s3](README.md) / bob-cli-s3.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.6t.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.6t.linker.w0.md) · **Assignee:** `bob-cli-s3.3` · **Size:** large
**Created:** 2026-11-29 14:26:42 EST · **Closed:** 2026-11-29 20:40:04 EST
**Plan:** [202611/capture\_percent\_task\_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md)

## Description

fresh: create fresh Next (`%f`) or fresh Ready P0 (`%f0`) tasks through stamp_fresh, enforce the eligibility and conflict rules on every parse surface, add additive JSON and human output, grammar 36.

## Notes

[2026-11-30T01:40:04Z · bob-cli-s3.3] Implemented %f/%f0 fresh capture: canonical birth stamps via stamp_fresh as final line transform (* for Next, space for Ready, ? preserved for derived Blocked), shared eligibility (existing-task Alt+F, unsupported writers, daily-note/_templates/_conflicts/bank scope, %f0 promotion for Pomodoro links and *), additive JSON fresh/fresh_lane (schema 1), human suffixes (fresh Next/Ready/Blocked fresh), grammar 36 + help + docs-gen. Verified: fresh CLI tests (22 pass), capture integration (2154 pass), capture_language lib (952 pass), freshness lib (163 pass), capture_parse/complete lib (263 pass), freshness+docs_reference (57 pass), just docs-check pass, cargo fmt clean, clippy gate clean for new code. Policy interface freshness::fresh_policy::{lane_for_ready,reject_shape,reject_scope,reject_ready_promotion} available to complete phase. Glossary handoff to docs retained per parent decisions (upkeep_birth_stamps=count, memory_glossary=yes, memory_decision_records=yes).

## Dependencies

- **Depends on:** [bob-cli-s3.2](bob-cli-s3.2.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [bob-cli-s3.4](bob-cli-s3.4.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s3.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.3.md) | [bob-cli-s3.3](bob-cli-s3.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4904aca`](https://github.com/bobs-org/bob-cli/commit/4904aca6219d8c09851515ff320d9c86f44649c6) | feat(capture): add %f/%f0 fresh task directives | [bob-cli-s3.3](bob-cli-s3.3.md) | 2026-11-29 20:41:35 EST |
