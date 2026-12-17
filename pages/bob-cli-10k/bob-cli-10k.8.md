# Bead: bob-cli-10k.8 — Finish the Bob Refs compatibility check and optional Mac interface

[Bead Pages](../README.md) / [bob-cli-10k](README.md) / bob-cli-10k.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9n.plan.md) · **Assignee:** `bob-cli-10k.8` · **Size:** medium
**Created:** 2026-12-17 10:21:32 EST
**Plan:** [202612/ref\_agent\_sidecar\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)

## Description

mac: Add JSON compatibility fixtures and, by default, implement and test the Mac actions.

## Notes

[2026-12-17T21:43:29Z · bob-cli-10k.8] Phase work implemented and locally verified: schema-1 agent/agent_url decoding+mapping+menu+copy+inspector in bob-mac-capture with 5-vector fixtures (Tests/Fixtures/refs-list-agent.json); portable swift build clean and swift test 3484 pass / 0 fail on athena; just docs-check passes. Mac host offline so scratch AppKit typecheck skipped; macos-ci-check staged via monitor for the pre-landing gate.

## Dependencies

- **Depends on:** [bob-cli-10k.7](bob-cli-10k.7.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10k.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.8.md) | [bob-cli-10k.8](bob-cli-10k.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@9362f2b`](https://github.com/bobs-org/bob-mac-capture/commit/9362f2b9a7e83126df7638dd76257a66a1902f44) | feat(refs): surface synthesis-agent attribution from bob ref list | [bob-cli-10k.8](bob-cli-10k.8.md) | 2026-12-17 16:46:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10k.7][1] | Confirm downstream phase remains open | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md

<!-- sase:referenced-by:end -->
