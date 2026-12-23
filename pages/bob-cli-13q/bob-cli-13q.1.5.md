# Bead: bob-cli-13q.1.5 — Restore, dismiss and undo from one Bob command

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.5` · **Size:** medium
**Created:** 2026-12-22 18:33:40 EST · **Closed:** 2026-12-23 03:45:46 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

resolve: In bob-cli, add guarded `bob conflicts resolve` and `bob conflicts undo`, which put a change back where it belonged, keep the note as it is, or reverse the last answer.

## Notes

[2026-12-23T08:45:31Z · bob-cli-13q.1.5] CONTRACT for bob-cli-13q.1.6 (card): docs/conflicts.md has it, under "bob conflicts resolve", "Answer JSON" and "When nothing is written". A client sends `resolve -i ID... -c KEY -R <revision of the list it shows> -f json` and `undo -r <undo.receipt> -f json`; -f json is refused without -R or -r. `-d` previews the exact file rows and writes nothing. answered[].line is where to put the cursor. Exit 3 means read the list again, never retry by itself; exit 2 agent_refused for agents. Every listed choice was planned against the note, so an item with only `keep` cannot be restored and `reason` says why. To restore from Recently removed, send the revision of a list made with -r. Copy the examples from tests/fixtures/conflicts/ and its answers/ directory (preview, resolved, stale, undone); undo.json now comes from the real command.

[2026-12-23T08:45:40Z · bob-cli-13q.1.5] HOOK for bob-cli-13q.1.9 (queue): `bob conflicts resolve` refuses choice keys it does not know. Handle `retry` and `dismiss` in Plan::make in src/native/conflicts/answer.rs, and give held changes their choices in report.rs. The journal kinds `applied` (receipt, answers, files, undo data) and `undone` are new; an older Bob skips them. tests/fixtures/conflicts/queue.json is still written by hand.

[2026-12-23T08:45:46Z · bob-cli-13q.1.5] Added bob conflicts resolve and undo: restore, keep, delete, -A for safe additions, -d preview, -R revision, receipts, agent refusal. Verified: full workspace tests pass (lib 11032, cli 5611, other binaries 989, 0 failed), cargo fmt --check, just lint, bob-docs check and just package-check pass. End-to-end tests with real syncs cover every choice every block-merge fixture offers, each undone byte for byte; a batch across notes in one commit; stale lists, occupied IDs and overlapping edits refused with nothing written; undo after syncs and with a later unrelated edit; unrelated dirty and staged files kept; no loss reported again, also offline; a reviewed clobber restore not quarantined again. On the real vault only the read-only list ran: 0 open, HEAD unchanged. Not run on macOS; CI covers that.

## Dependencies

- **Depends on:** [bob-cli-13q.1.3](bob-cli-13q.1.3.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13q.1.4](bob-cli-13q.1.4.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13q.1.6](bob-cli-13q.1.6.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13q.1.9](bob-cli-13q.1.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.5/README.md) | [bob-cli-13q.1.5](bob-cli-13q.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d9e410f`](https://github.com/bobs-org/bob-cli/commit/d9e410f809720f5469c05db6547e0a58f4ddbb2e) | feat(conflicts): put a set-aside change back, keep the note, or undo that | [bob-cli-13q.1.5](bob-cli-13q.1.5.md) | 2026-12-23 03:47:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.12][1] | Need the notes earlier phases left for the drill | 1 |
| read-by | [agent:bob-cli-13q.1.3][2] | Need the consumer phase scope | 1 |
| read-by | [agent:bob-cli-13q.1.5][3] | Confirm scope and notes before closing | 3 |
| read-by | [agent:bob-cli-13q.1.6][4] | Sibling phase notes for contracts the card draws from | 1 |
| read-by | [agent:bob-cli-13q.1.7][5] | See what the prior phase built | 1 |
| read-by | [agent:bob-cli-13q.1.9][6] | Sibling phase notes for queue phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.9/README.md

<!-- sase:referenced-by:end -->
