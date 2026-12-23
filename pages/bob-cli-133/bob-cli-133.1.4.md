# Bead: bob-cli-133.1.4 — Open new task recipes ready to type

[Bead Pages](../README.md) / [bob-cli-133.1](bob-cli-133.1.md) / bob-cli-133.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.4` · **Size:** small
**Created:** 2026-12-22 12:06:53 EST · **Closed:** 2026-12-22 14:04:35 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

## Description

obsidian-blocks: In bob-plugins, handle Enter on a verified new task recipe opener. Test native pairing, Vim, indentation, undo and the first typed completion in the editor harness from obsidian-menu.

## Notes

[2026-12-22T19:04:17Z · bob-cli-133.1.4] PROPOSED FOLLOW-UP: bob-plugins scripts/test-ledger-tools-task-tags.cjs:180 can time out in test:unit. It runs cargo run on bob-cli with a 300 s limit, so a cold target or a second build of bob-cli running at the same time (npm run docs:check, for example) fails it with ETIMEDOUT. It passed in 7 s once the build was warm. Building first, or skipping without a built binary, would make it steady.

[2026-12-22T19:04:23Z · bob-cli-133.1.4] PROPOSED FOLLOW-UP: With backtick pairing off, a new ```sase opener typed above another ``` block in the same task takes that block's closer, so the recipe swallows it. This phase respects any existing matching closer, as planned. The note index without the new opener could tell the two apart.

[2026-12-22T19:04:29Z · bob-cli-133.1.4] Hand-off. NATIVE PAIRING, measured in Obsidian 1.15.1: the third backtick writes a matching closer on the next line, so Obsidian's own Enter already leaves a usable recipe and Bob SASE lets it stand. Bob SASE takes Enter for tildes, for four or more backticks (the pair stays three long and no longer fits), and with pairing off. Vim replace mode reports insertMode true, so the check also reads mode and overwrite. ADDED: api.snippets.isSessionActive(view) in Bob Snippets, so Enter yields inside a snippet field. SYNC: bob-sase and bob-snippets each with -p, because a full sync still refuses over the unlanded bob-navigation-hotkeys build from dev_14. The perf failure noted on bob-cli-133.1.2 (anatomyRoles.has link) is fixed upstream by 38ee9bab. UNVERIFIED: typing a new recipe on a Mac.

[2026-12-22T19:04:35Z · bob-cli-133.1.4] Enter on a new task recipe opener now leaves an empty, indented payload line and one matching closer, in one undo step. Verified on 38ee9bab plus this change. Real Obsidian e2e passes every stage; its new stage types individual key events in Source and Live Preview with backtick pairing and Vim each on and off, checks the closer, caret, single undo and the first % or #p with scans held back, and checks that Enter stays native for invalid, nested, ambiguous, closed, duplicate, trailing-text, Shift+Enter, Vim normal and replace cases. Unit suite 13,640 pass, 0 fail, 8 skipped. test:perf 57 of 57, 1.90 to 2.27 ms CPU per edit in a recipe against the 12.5 ms gate. validate, build:check and docs:check pass, and the opt-in real-server tests pass. bob-sase and bob-snippets are synced to the vault and match byte for byte.

## Dependencies

- **Depends on:** [bob-cli-133.1.3](bob-cli-133.1.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-133.1.7](bob-cli-133.1.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-133.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.4/README.md) | [bob-cli-133.1.4](bob-cli-133.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@838d92c`](https://github.com/bobs-org/bob-plugins/commit/838d92cc979e37c014041e946f8450ebe8528405) | feat(bob-sase): open a new task recipe ready to type on Enter | [bob-cli-133.1.4](bob-cli-133.1.4.md) | 2026-12-22 14:05:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-133.1.7][2] | Check sibling phase notes and landed work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.7/README.md

<!-- sase:referenced-by:end -->
