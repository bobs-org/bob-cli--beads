# Bead: bob-cli-14.2 — bob capture-rewrite and the bare @@ absorption rule

[Bead Pages](../README.md) / [bob-cli-14](README.md) / bob-cli-14.2

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0cv](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0cv.md) · **Assignee:** `bob-cli-14.2` · **Size:** medium
**Created:** 2026-08-24 15:03:22 EDT · **Closed:** 2026-08-24 15:05:44 EDT
**Plan:** [202608/capture\_global\_destination\_anywhere.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_global_destination_anywhere.md)

## Description

rewrite: add the `bob capture-rewrite` subcommand that turns a bare `@@` into `@@<payload>` by absorbing the item's local destination marker (or the draft's other declaration), deleting the source token and returning edits, cursor, and a human summary.

## Dependencies

- **Depends on:** [bob-cli-14.1](bob-cli-14.1.md) ✓ · ⧖ 2026-08-24
- **Blocks:** [bob-cli-14.3](bob-cli-14.3.md) ✓ · ⧖ 2026-08-24
