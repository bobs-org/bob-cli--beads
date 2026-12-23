# Bead: bob-cli-13r.1.9 — Build the Answer Card

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.9` · **Size:** medium
**Created:** 2026-12-22 20:33:27 EST · **Closed:** 2026-12-23 02:17:00 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

answer-card: build the Obsidian card that confirms the answer, picks or creates a topic, and files the record through bob.

## Notes

[2026-12-23T07:16:29Z · bob-cli-13r.1.9] HANDOFF for close-guard (bob-cli-13r.1.10): the card is bob-ledger-tools 1.198.0 api.answers v1 (bob-plugins docs/develop/plugin-apis.md, "Answer Card v1"). open({ locator, title?, note?, error?, openingKeys? }) never writes; it resolves { filing }, or { cancel: true, error } when the task must stay open. file(filing) runs bob questions file and resolves { ok: true, action, changed, question, form } or { ok: false, code, message }. After a failed file, call open again with error: message; the typed text is still there. Pass the held keys of the closing chord as openingKeys. bob writes the files itself, so re-read the note from disk before editing it for the close. No gesture opens the card yet: remove the sentence that says so in docs/question-tasks.md. The bob on athena (0.10.0+174.gd2e9eba) has no questions command, so there the card reports unsupported until bob is updated.

[2026-12-23T07:16:38Z · bob-cli-13r.1.9] PROPOSED FOLLOW-UP: The [[ link list under prose fields has low contrast — measured in the Answer Card e2e: bob-link-band-title, -count and -folder are 2.30:1 in light and 2.97:1 in dark, and -match is 3.83 to 4.26:1 in light (bob-navigation-hotkeys styles.css; small text needs 4.5:1). It predates this phase, and the e2e leaves that list out of its contrast check.

[2026-12-23T07:16:44Z · bob-cli-13r.1.9] PROPOSED FOLLOW-UP: scripts/test-ledger-tools-nav-groups-tree-performance.cjs "tree index builds 8,000 files within 30 ms best-of-5 CPU" still flakes on a busy athena — alternating runs at load 37 to 74 failed 1 of 12 on clean base 8fee66db and 2 of 12 with this change (30.56 to 36.61 ms). Same flake as noted on bob-cli-xq.3, bob-cli-y7.4 and bob-cli-109.5.1.

[2026-12-23T07:17:00Z · bob-cli-13r.1.9] Built the Answer Card in bob-plugins (bob-ledger-tools 1.198.0) behind api.answers v1, with user and API docs. Everything it shows comes from bob questions file dry runs, and it writes nothing until confirmed. Real Obsidian with real keys, a scratch vault and bob built from 37394e1d7: agent answer, empty question, new topic, taken title, differing record, failing bob, old bob and [[ links all pass with no renderer exceptions. Every state was checked for contrast and spill in light, dark and forced colors, and the light and dark screenshots were read by eye. Unit suite 815 files, 0 failing (23 new tests); validate, build:check and docs:check pass. test:perf 61/62: the 8,000-file tree index budget failed, and it also fails now and then on the clean base (note above). bob plugins sync ran without -F and startup smoke passes before and after it. The sync deployed the uncommitted build, because the commit lands with this turn's final declaration. No gesture opens the card yet; that is bob-cli-13r.1.10. No memory notes were edited.

## Dependencies

- **Blocks:** [bob-cli-13r.1.10](bob-cli-13r.1.10.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.5](bob-cli-13r.1.5.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.8](bob-cli-13r.1.8.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.9/README.md) | [bob-cli-13r.1.9](bob-cli-13r.1.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b8d4bdc`](https://github.com/bobs-org/bob-plugins/commit/b8d4bdcdb322e653e99036cd1fbb7406cddec118) | feat(questions): confirm an answer and its topic on one card | [bob-cli-13r.1.9](bob-cli-13r.1.9.md) | 2026-12-23 02:17:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13r.1.10][1] | What the Answer Card phase delivered | 1 |
| read-by | [agent:bob-cli-13r.1.9][2] | Recheck notes and scope before closing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.9/README.md

<!-- sase:referenced-by:end -->
