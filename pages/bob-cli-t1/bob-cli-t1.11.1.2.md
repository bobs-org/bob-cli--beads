# Bead: bob-cli-t1.11.1.2 — Isolate preview observation without weakening freshness

[Bead Pages](../README.md) / [bob-cli-t1.11.1](bob-cli-t1.11.1.md) / bob-cli-t1.11.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) · **Assignee:** `bob-cli-t1.11.1.2` · **Size:** medium
**Created:** 2026-12-02 14:06:08 EST · **Closed:** 2026-12-02 16:04:55 EST
**Plan:** [202612/capture\_main\_actor.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md)

## Description

preview_state: move preview presentation and its held-output state into a scoped observable owner, migrate preview and footer consumers, and preserve the approved dim cue, current-draft authorization, and explicit-preview behavior.

## Notes

[2026-12-02T20:56:46Z · bob-cli-t1.11.1.2] PROPOSED FOLLOW-UP: Restore docs-check word-budget headroom — just docs-check reports four untouched pages over budget: docs/develop/plugins/validation.md (9,268/8,000), docs/reference/configuration.md (6,044/6,000), docs/reference/json-outputs.md (6,017/6,000), and mounted docs/reference/mac-capture/capture-previews.md (6,253/6,000). No open or in-progress task matched these page paths or budget terms.

[2026-12-02T21:04:55Z · bob-cli-t1.11.1.2--1] Added CapturePreviewPresentationState as the preview presentation owner and scoped subscriptions across the preview pane, footer, open hints, record card, and editor ghost overlay. CapturePanelModel retains freshness checks and submit authorization; added a publication regression. Verification: swiftc frontend parse and swift build passed, and just portable-check passed (3,030 tests, 1 skipped, 0 failures). just docs-check found four untouched pages over their word budgets; this was recorded as a proposed follow-up. macOS-specific app and test targets remain unverified because the Mac host timed out.

## Dependencies

- **Depends on:** [bob-cli-t1.11.1.1](bob-cli-t1.11.1.1.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.11.1.3](bob-cli-t1.11.1.3.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.2.md) | [bob-cli-t1.11.1.2](bob-cli-t1.11.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`612f1f4`](https://github.com/bobs-org/bob-cli/commit/612f1f4f496ec89ffae3d385143e357dca0cc3a8) | docs(capture): document preview presentation boundary | [bob-cli-t1.11.1.2](bob-cli-t1.11.1.2.md) | 2026-12-02 16:06:11 EST |
| bob-mac-capture | [`bob-mac-capture@3cdae5a`](https://github.com/bobs-org/bob-mac-capture/commit/3cdae5a740a329df6b74cc0131fb2e82a03ffc79) | refactor(capture): isolate preview presentation state | [bob-cli-t1.11.1.2](bob-cli-t1.11.1.2.md) | 2026-12-02 16:06:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.11.1.3][1] | need child phases status | 2 |
| read-by | [agent:bob-cli-t1.11.1.land--5][2] | Confirm four child phases closed and capture verified notes before landing t1.11.1 | 1 |
| read-by | [agent:bob-cli-t2.4--1][3] | Check whether this task records the same clean-base json-outputs docs budget failure | 1 |
| read-by | [agent:bob-cli-t6.3][4] | Inspect the existing clean-base docs-check failure report before deciding whether this phase needs another follow-up note | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.4.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.3/README.md

<!-- sase:referenced-by:end -->
