# Bead: bob-cli-12d.1.4 — Show a and its count in the Mac idle agenda

[Bead Pages](../README.md) / [bob-cli-12d.1](bob-cli-12d.1.md) / bob-cli-12d.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-12d--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.md) · **Assignee:** `bob-cli-12d.1.4` · **Size:** medium
**Created:** 2026-12-22 00:06:36 EST
**Plan:** [202612/agent\_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_walk.md)

## Description

capture: In bob-mac-capture, decode the optional `agent_walk` object and render `a` with its hue and count in selector order, tolerate older Bob versions, update docs and pass the macOS checks.

## Notes

[2026-12-22T08:55:59Z · bob-cli-12d.1.4] PROGRESS: the a mark is implemented and checked in the bob-mac-capture workspace clone, not landed. It is layered on the unlanded bob-cli-129.1.3 snapshot (CI run 50998467093), as the plan requires, and waits for that to land. Checked: 3733 portable tests on athena; swift format lint exit 0; docs-check; scratch Mac release bundle; BobMacCaptureTests typecheck; 15 hosted title-row tests and renders run on the Mac through a scratch XCTest shim. Not done: rebase onto the landed t commit, Scripts/macos-ci-check, push, exact-SHA macOS CI. Finding: five two-digit marks plus Keep, off-clock and stale text at 620 pt cut Today to T..., so Today is now fixed-size and the stale caption shortens instead. Larger type cannot be exercised: the title render is byte-identical at dynamicTypeSize accessibility2 on macOS.

## Dependencies

- **Depends on:** [bob-cli-129.1.3](../bob-cli-129/bob-cli-129.1.3.md) ◐ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-12d.1.1](bob-cli-12d.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-12d.1.5](bob-cli-12d.1.5.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-12d.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.1.4.md) | [bob-cli-12d.1.4](bob-cli-12d.1.4.md) | 0 |
