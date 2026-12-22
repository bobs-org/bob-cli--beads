# Bead: bob-cli-133.1.1 — Fix sase-core completion after a directive value and quiet recipe prose

[Bead Pages](../README.md) / [bob-cli-133.1](bob-cli-133.1.md) / bob-cli-133.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.1` · **Size:** small
**Created:** 2026-12-22 12:06:51 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

## Description

server-context: In gh:sase-org/sase-core, stop a colon directive from claiming the caret after its value ends, apply the existing directive left-boundary rule to completion, and return no file-history or snippet rows for automatic requests in bob_block recipe documents. Cover both client URI forms.

## Dependencies

- **Blocks:** [bob-cli-133.1.7](bob-cli-133.1.7.md) ◐ · ⧖ 2026-12-22
