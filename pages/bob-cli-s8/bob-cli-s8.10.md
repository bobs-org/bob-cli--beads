# Bead: bob-cli-s8.10 — bob-mac-capture: the idle agenda day ribbon row

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.10` · **Size:** large
**Created:** 2026-11-30 04:07:07 EST · **Closed:** 2026-11-30 19:19:28 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:89e465e01b25e50ec0781ca7 | attached via sase artifact create --bead |
| related | file:explicit:c60b84354d9233c3c309d799 | attached via sase artifact create --bead |
| related | file:explicit:ecb38c88aee15211c21c0516 | attached via sase artifact create --bead |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

mac-day-ribbon: decode day_span, draw one fixed ribbon row under the title with right-aligned totals and an open-gap hint, tick it each minute, fold it to text, speak bob's summary, and land it green on exact-SHA macOS CI.

## Notes

[2026-11-30T22:29:33Z · bob-cli-s8.10] PROPOSED FOLLOW-UP: docs-check lint budget failures are pre-existing on clean base and unrelated to this phase. Reproduce: protocol.md HEAD is 6012 words and capture-panel.md HEAD is 6149 words, both over the 6000-word reference cap before this phase touched them (worktree: protocol 6043 after the mandated day_span row, capture-panel unchanged at 6149). Evidence: just docs-check reports docs/reference/mac-capture/capture-panel.md 6010 words and protocol.md 6025 words over budget. The one-line day_span capability row in protocol.md is plan-mandated and keeps the file over its already-exceeded cap. -r Record pre-existing docs-check failure with clean-base evidence

[2026-12-01T00:19:08Z · bob-cli-s8.10--4] PROPOSED FOLLOW-UP: Linux lint job fails on swiftformat warnings across many untouched files (CaptureNotebookPreviewView, RefsVisualTokens, CapturePomodoroLineTokens, CaptureAgendaDayRibbonView, plus pre-existing warnings in CaptureAgendaView/CaptureAgendaRowMeasurer). macOS Lint step passes (warnings only). Unrelated to the day-ribbon height fix; consider a repo-wide swiftformat pass or relaxing Linux lint to warnings.

[2026-12-01T00:19:28Z · bob-cli-s8.10--4] Done. Day-ribbon height fix landed in bob-mac-capture as 6895f89a (keep): CaptureAgendaView moves .dayRibbon bottomPad to the 0 group since pinned heights are row totals; CaptureAgendaRowMeasurer returns pinned 44/19pt for .dayRibbon rows based on accessoryText. Root cause: planner budgets pinned 44/19pt but the row view added a 4pt bottom pad and the measurer rendered fallback text (17pt). Checks: athena swift test 2956 tests 0 failures 1 skipped; Mac scratch Scripts/bundle.sh and typecheck-tests.sh all 4 targets PASS (scratch removed). Exact-SHA macOS gate: snapshot 89d79e365b006dd992f3c54871e73bd0f6bc33e4 (base 6895f89a), run 46538054950 conclusion success; every required macOS step green: Lint, Build, Test (all suites 0 failures incl. testDayRibbonPlansMatchRenderedHeight), Bundle, Verify plist+signature, Launch smoke, Install/reinstall. Render evidence: inspected running/compact/open-gap/open-gap-high-contrast/partial PNGs at 620+760 light+dark; representatives attached as artifacts (running 760 light/dark, open-gap high-contrast 760 dark). epic-symbols: no entries. Unrelated Linux lint failure recorded as PROPOSED FOLLOW-UP note.

## Dependencies

- **Blocks:** [bob-cli-s8.12](bob-cli-s8.12.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s8.5](bob-cli-s8.5.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.10.md) | [bob-cli-s8.10](bob-cli-s8.10.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a0fa146`](https://github.com/bobs-org/bob-cli/commit/a0fa1463985757616576cdcc8c54cb8de647a8c0) | docs(gap-time): describe Capture panel day ribbon | [bob-cli-s8.10](bob-cli-s8.10.md) | 2026-11-30 17:41:29 EST |
| bob-mac-capture | [`bob-mac-capture@992e1a2`](https://github.com/bobs-org/bob-mac-capture/commit/992e1a211441312d279d7036372e52051713ff84) | feat(agenda): paint idle day ribbon with tick and folds | [bob-cli-s8.10](bob-cli-s8.10.md) | 2026-11-30 17:42:19 EST |
| bob-mac-capture | [`bob-mac-capture@f7edfbd`](https://github.com/bobs-org/bob-mac-capture/commit/f7edfbd68a96dbcbd4ff4d8275f366a0b3bb5e9d) | fix(agenda): paint gap hairline with tertiary label color | [bob-cli-s8.10](bob-cli-s8.10.md) | 2026-11-30 18:15:59 EST |
| bob-mac-capture | [`bob-mac-capture@6895f89`](https://github.com/bobs-org/bob-mac-capture/commit/6895f89ae368ef90b880e30ffd6b4745ebd9470d) | fix(agenda): pin day-ribbon measured and rendered heights to planner totals | [bob-cli-s8.10](bob-cli-s8.10.md) | 2026-11-30 18:35:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.10--1][1] | continuing day ribbon follow-up: need status and remaining plan | 1 |
| read-by | [agent:bob-cli-s8.10--2][1] | check bead status continuing s8.10 | 1 |
| read-by | [agent:bob-cli-s8.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s8.10.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
