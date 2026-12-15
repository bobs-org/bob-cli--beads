# Bead: bob-cli-tv.2 — bob gaps check, bob gaps note -m, and list hints

[Bead Pages](../README.md) / [bob-cli-tv](README.md) / bob-cli-tv.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jn.md) · **Assignee:** `bob-cli-tv.2` · **Size:** medium
**Created:** 2026-12-03 13:35:05 EST · **Closed:** 2026-12-03 15:40:52 EST
**Plan:** [202612/gap\_notes\_follow\_their\_stretch.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes_follow_their_stretch.md)

## Description

gaps-check: a read-only lint over a day or a Stats range with error/warning findings, exact fix commands, and exit 1 on errors; a -m/--move-to option on bob gaps note; proven-move hints in bob gaps list.

## Notes

[2026-12-03T20:40:33Z · bob-cli-tv.2] PROPOSED FOLLOW-UP: Restore just check Clippy gate: clean HEAD reproduces the three collapsible_if errors already tracked by bob-cli-tf plus clippy::needless_borrow at src/native/gap_notes/follow.rs:826; address the latter and clear bob-cli-tf sites before rerunning just check (clean-base ToolRun 9303292fd7571246e704fc6f25774644; worktree ToolRun ea7d90e1bb56e9314a96778846920d44).

[2026-12-03T20:40:52Z · bob-cli-tv.2] Implemented bob gaps check with human/JSON findings, statuses, range handling, list move hints, and bob gaps note -m with validation/dry-run; documented the contract. Verified 7 focused CLI tests, cargo fmt --check, git diff --check, and just docs-check. just check fails at Clippy with the same four errors on clean HEAD; recorded the follow-up and cited bob-cli-tf. epic-symbol check was empty.

## Dependencies

- **Depends on:** [bob-cli-tv.1](bob-cli-tv.1.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tv.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.2/README.md) | [bob-cli-tv.2](bob-cli-tv.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`19fa609`](https://github.com/bobs-org/bob-cli/commit/19fa60964e03d716818c6d8174dff3fe9073713e) | feat(gaps): add range diagnostics and note moves | [bob-cli-tv.2](bob-cli-tv.2.md) | 2026-12-03 15:42:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tv.2][1] | Need the phase scope, design file, and prior notes before completing this assigned work | 1 |
| read-by | [agent:bob-cli-tv.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md

<!-- sase:referenced-by:end -->
