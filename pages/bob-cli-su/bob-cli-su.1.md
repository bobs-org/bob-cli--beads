# Bead: bob-cli-su.1 — Close Pomodoro-name minting to the configured vocabulary

[Bead Pages](../README.md) / [bob-cli-su](README.md) / bob-cli-su.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1io](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1io.md) · **Assignee:** `bob-cli-su.1` · **Size:** medium
**Created:** 2026-12-01 14:58:16 EST · **Closed:** 2026-12-01 15:54:01 EST
**Plan:** [202612/capture\_type\_unique\_prefix\_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md)

## Description

name-closure: in bob-cli, add one shared gate so that, when `types:` is valid, user-authored writes refuse to mint or rename to a Pomodoro name whose components are not all configured types. It drops non-type create and Recent rows from completion, updates the shared vectors, docs, and CLI help, and ships as `feat(capture)!`.

## Notes

[2026-12-01T20:53:38Z · bob-cli-su.1] PROPOSED FOLLOW-UP: just check clippy is red on clean master c56a1203 — unused capture_language multi_note_* re-exports/helpers and clippy::collapsible_if in src/native/capture/output.rs:4746; not caused by name-closure

[2026-12-01T20:54:01Z · bob-cli-su.1] Name-closure shipped: user mint/rename of a Pomodoro name requires every + component to be a configured type when types: is valid. Verified mintable_name unit tests, MEET/typed-implicit ungated, named relocation refuse, CLI name_closure/theme_warnings/complete_themes/pomodoro_name/themes_rename/themes_split, docs-gen, docs-check. epic-symbols empty. just check clippy fails on pre-existing capture_language unused and output.rs collapsible_if (recorded as PROPOSED FOLLOW-UP).

## Dependencies

- **Blocks:** [bob-cli-su.2](bob-cli-su.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-su.3](bob-cli-su.3.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-su.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.1/README.md) | [bob-cli-su.1](bob-cli-su.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e812f1b`](https://github.com/bobs-org/bob-cli/commit/e812f1b1f35bb0b3196a4ce0b08592604092bdab) | feat(capture)!: close Pomodoro-name minting to configured types | [bob-cli-su.1](bob-cli-su.1.md) | 2026-12-01 15:55:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-su.1][1] | Need current status, notes, and whether earlier work landed | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.1/README.md

<!-- sase:referenced-by:end -->
