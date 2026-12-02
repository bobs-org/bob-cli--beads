# Bead: bob-cli-t1.2 — Mac keystroke signposts and the capture-perf-report script

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.2` · **Size:** small
**Created:** 2026-12-02 09:13:15 EST · **Closed:** 2026-12-02 09:43:31 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:57b0d946e2841244cbd205f8 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

mac-signposts: in bob-mac-capture, add the missing signpost spans (completion per context, token-start refetch, applyParse UI, picker index, keystroke-to-paint, preview settled, first parse after submit). Check in Scripts/capture-perf-report, which turns `log show` output into p50/p95 per span, and record the existing-span baseline from the Mac.

## Notes

[2026-12-02T14:43:14Z · bob-cli-t1.2] PROPOSED FOLLOW-UP: keystroke-span baseline (parse/completion/preview/rewrite/panel-order/capture-related) still owed from a live Mac typing session; the unified log purges this subsystem within ~30 min, so accept must capture it just before measuring the new build

[2026-12-02T14:43:22Z · bob-cli-t1.2] PROPOSED FOLLOW-UP: docs-check lint fails on the clean tree too (docs/reference/capture-syntax.md word budget); unrelated to this phase

[2026-12-02T14:43:31Z · bob-cli-t1.2] mac-signposts done and verified: 7 new signpost spans via CaptureSignpost (completion-context, completion-refetch x10 sites, apply-parse-ui, picker-index, keystroke/keystroke-painted, preview-settled, post-submit-first-parse), Scripts/capture-perf-report + 9 unit tests wired into check-scripts and CI, docs/diagnostics.md + ci.md updated. Verified: check-scripts green (9+9+43 tests), mac scratch release bundle + typecheck-tests both exit 0 with zero errors, existing-span baseline artifact registered (agenda/refs/templates only; keystroke spans owed per bead note). No memory edits. Changes uncommitted in the linked bob-mac-capture checkout for the land agent (no push, no macos-ci-check).

## Dependencies

- **Blocks:** [bob-cli-t1.12](bob-cli-t1.12.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.9](bob-cli-t1.9.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.2/README.md) | [bob-cli-t1.2](bob-cli-t1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@1afefba`](https://github.com/bobs-org/bob-mac-capture/commit/1afefba0e7513eef8593dec405d028b6ce74f9a9) | feat(capture): add Signposts perf spans and capture-perf-report tool | [bob-cli-t1.2](bob-cli-t1.2.md) | 2026-12-02 09:44:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.2][1] | Need phase notes | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.2/README.md

<!-- sase:referenced-by:end -->
