# Bead: bob-cli-13r.1.12 — Turn question tasks on and document them

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.12

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.12` · **Size:** medium
**Created:** 2026-12-22 20:33:28 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

turn-on: check every machine, enable the type in chezmoi, add the chosen topics, publish the docs and make the approved memory changes.

## Notes

[2026-12-23T11:26:52Z · bob-cli-13r.1.12] Progress: everything is ready and the switch lands with this turn; a follow-up applies it and closes this bead. bob on athena and apollo is c96707448 and on the Mac 9425a709c (newest Mac build; it has capture-answer). Plugins with the close guard are deployed on all three, sase-bob 0f256d0 is on athena and apollo. The whole flow passed in a scratch vault with the new config: refused unanswered and unfiled closes, agent answer, agent filing refused, close in one draft, reopen and close again (one record), cancel, archive and restore with both links repaired, check clean. Topics SASE and Bob are in the live question album (vault e694e414a). Left: apply chezmoi on the three machines, live list and check, refresh the bob_claim skill copies, reload the plugins in the Mac Obsidian.

[2026-12-23T11:27:01Z · bob-cli-13r.1.12] PROPOSED FOLLOW-UP: mark decisions:open-pomodoro-names-follow-task-links partly superseded by decisions:questions-file-before-done — its claim that every live Task Link agrees with its entry name has an exception now: a question under MEET keeps its type. This epic did not authorize editing that note; the new record names the exception.

[2026-12-23T11:27:06Z · bob-cli-13r.1.12] PROPOSED FOLLOW-UP: bob questions list -t cannot find a question in the done/ archive ("no live note matches"), while bob questions file and check can. docs/questions.md now says so; making -t read the archive would be better. Seen with bob c96707448 in a scratch vault.

[2026-12-23T11:27:12Z · bob-cli-13r.1.12] PROPOSED FOLLOW-UP: bob capture --help still says a whole-item !note:block-id takes no children, but grammar 58 accepts answer, topic, title and detail bullets under a question. Update the help text in src and the generated CLI reference.

## Dependencies

- **Depends on:** [bob-cli-13r.1.10](bob-cli-13r.1.10.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.11](bob-cli-13r.1.11.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.7](bob-cli-13r.1.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13r.1.12.md) | [bob-cli-13r.1.12](bob-cli-13r.1.12.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a3dc841`](https://github.com/bobs-org/bob-cli/commit/a3dc841fd16d85989b7ac67626d38a100f156ec3) | docs(questions): show how to ask a question and keep its answer | [bob-cli-13r.1.12](bob-cli-13r.1.12.md) | 2026-12-23 06:30:39 EST |
| chezmoi | [`chezmoi@29f301d`](https://github.com/bbugyi200/dotfiles/commit/29f301db77920f2f56af9e3d1be37e083df0b068) | feat(bob): turn on question tasks | [bob-cli-13r.1.12](bob-cli-13r.1.12.md) | 2026-12-23 06:31:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13r.1.11][1] | Neighbor phase scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.11/README.md

<!-- sase:referenced-by:end -->
