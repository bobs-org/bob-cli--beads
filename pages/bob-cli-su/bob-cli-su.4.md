# Bead: bob-cli-su.4 — Mac applies auto\_apply, peels on Backspace, and guards Return

[Bead Pages](../README.md) / [bob-cli-su](README.md) / bob-cli-su.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1io](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1io.md) · **Assignee:** `bob-cli-su.4` · **Size:** medium
**Created:** 2026-12-01 14:58:17 EST
**Plan:** [202612/capture\_type\_unique\_prefix\_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md)

## Description

mac-apply-peel: in bob-mac-capture, decode `auto_apply` and `accelerator`. Apply the expansion only after a single typed character, when draft, caret, and generation match, as its own undo group. Arm a one-shot Backspace peel that reopens completion, keep ⌘Z literal, hold Return until the in-flight expansion resolves, and gate on exact-SHA macOS CI.

## Dependencies

- **Depends on:** [bob-cli-su.2](bob-cli-su.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-su.5](bob-cli-su.5.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-su.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.4/README.md) | [bob-cli-su.4](bob-cli-su.4.md) | 0 |
