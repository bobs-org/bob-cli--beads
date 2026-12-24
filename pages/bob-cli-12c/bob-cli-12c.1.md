# Bead: bob-cli-12c.1 — Ctrl-F Go To search and one-meaning slash and backslash aliases

[Bead Pages](../README.md) / [bob-cli-12c](README.md) / bob-cli-12c.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-12c](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.md) · **Assignee:** `bob-cli-12c.1.land`
**Created:** 2026-12-21 22:15:48 EST · **Closed:** 2026-12-23 21:29:12 EST
**Plan:** [202612/ctrl\_f\_go\_to.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ctrl_f_go_to.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ctrl_f_go_to.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ctrl_f_go_to.md

<!-- sase:links:end -->

## Description

Ctrl-F searches tasks from any capture draft, a second Ctrl-F flips to notes and back, and `/` always means `#` while `\` always means `%`, including at the start of a line.

## Notes

[2026-12-24T01:33:56Z · bob-cli-12c.1.land] Landing audit before repair. All three phases closed done, 21 notes reviewed, no NO COMMIT entries. CLI 59e2e9850 and ee4d21a07, Mac 1171adc6 and dac3d8a3 are on master. Reviewed intervening changes, including machine completions, draft links, question answers, clips, snippets and recipe edits. Accepted backslash-to-percent and only the three glossary changes are in place. Grammar 60 follows revisions 55–59. Preserve the later request bob-cli-14h (Mac 14f946e8, CLI 0ad02d157). Ctrl-F opens Tasks on an empty draft, moves the caret otherwise, Ctrl-Shift-F searches over any draft, and either switches scope in the card. Verified empty --goto inputs, history scopes, warm rows, submit guards, retained text/selection and caret Go To in code and tests. CLI check run 0903dded… passed before docs-only ef32aed18 and CI 51480522318 passed for ee4d21a07. Mac 51304997820 and 51465205404 passed, the latter covering the identical dac3d8a3 tree per --landed. No epic symbols and no symvision recipe. Remaining epic work: record.rs classify_region_token still refuses /fix as a Go To marker. I reproduced record_marker_unsupported with the installed f4227af binary in a temporary album. The record.rs blob ce2105016e41 is identical at ee4d21a07. A tale will repair this, verify, return bob-cli-12c, close and update the plan.

[2026-12-24T01:34:03Z · bob-cli-12c.1.land] Follow-up triage before the landing tale. No causally related active epic. bob-cli-12c.1.1 #2: corroborated bob-cli-zb (ledger) and bob-cli-rs (navigation). Both pages were trimmed and are back at exactly 6000/6000 words at bob-plugins 8b768fac. Declined a new URL task because 9edcd7e5e removed the dead block-id-prompt citation and the final docs gate passed. bob-cli-12c.1.2 #1: corroborated bob-cli-14r for copy ordering, including the phase full-suite failure and 440 passing serial Linux XCTest probes at dac3d8a3. #2/#4 withdrawn in #5: no new quota task, ce274e64 and d2e9ebaa0 handle rate limits before auth, both scripts match. #3: filed separate small flakes bob-cli-15j for machine-menu Undo and bob-cli-15k for the explicit-null tip probe. Neither is the legacy hash-tip case in bob-cli-14f, which now has a note with the renamed test. bob-cli-12c.1.3 #2/#7/#9: corroborated bob-cli-qk, whose evidence already covers this exact late chooser list test. The blank slash guard failure in #5 was fixed in dac3d8a3. The separately tracked clip lock flake bob-cli-157 did not recur in the passing check.

[2026-12-24T02:29:12Z · bob-cli-12c.1.land--code] Verified all three phases, decisions and intervening changes across CLI and Mac. Preserved bob-cli-14h caret behavior and Ctrl-Shift-F over drafts, empty --goto queries, scope switching and draft retention. Grammar 60 gives slash and backslash their new aliases and preserves slash text including record notes. Record regression tests, sase tool run check (9d2dbc99405536a227cb245e318153ff) and just docs-check passed. Parse and dry-run of a valid record moved by about 2% or less after a swapped-slot control, with identical output. Also removed two stale capture.md references to the retired whole-draft slash checks. Reviewed c39bf74bb and 7aa60b51e, neither touches these paths. Corroborated bob-cli-12c.1.1 docs issues on bob-cli-zb and bob-cli-rs. No URL task needed after 9edcd7e5e. For bob-cli-12c.1.2, corroborated bob-cli-14r, declined a quota task after ce274e64 fixed it, and filed bob-cli-15j and bob-cli-15k for Undo and null-tip races. Corroborated the bob-cli-12c.1.3 meeting chooser failure on bob-cli-qk.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-12c.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.1.land.md) | [bob-cli-12c.1](bob-cli-12c.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5148ca1`](https://github.com/bobs-org/bob-cli/commit/5148ca1cc9a7ed0b40c2b6e186c2fc84e6dbe2e0) | fix(capture): keep single-slash words as text in record notes | [bob-cli-12c.1](bob-cli-12c.1.md) | 2026-12-23 21:31:08 EST |
| bob-cli--plans | [`bob-cli--plans@a375c81`](https://github.com/bobs-org/bob-cli--plans/commit/a375c81785f446aa0fe8486ce72c79174376eda2) | docs(plans): mark the Ctrl-F Go To epic done | [bob-cli-12c.1](bob-cli-12c.1.md) | 2026-12-23 21:31:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13b.land][1] | Check ownership and duplicates for bob-cli-13b child proposals and CI waits | 1 |
| read-by | [agent:bob-cli-13m.1.land][2] | Check whether this epic already owns the flaky copy-sequence test | 1 |
| read-by | [agent:research.bob-cli-13a.cdx][3] | Verify original CI changes, earlier test failures, and conflicts without relying on swarm reports | 3 |
| read-by | [agent:research.bob-cli-13a.cld][4] | Reconstruct Mac CI waits for bob-cli-13a | 1 |
| read-by | [agent:research.bob-cli-13a.gem][5] | Investigate macOS CI waiting times for bob-cli-13a | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
