# Bead: bob-cli-79 — Project promotion fails 'project anchors could not be persisted' when a concurrent frontmatter write lands after the seed

[Bead Pages](../README.md) / bob-cli-79

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-78.land` · **Size:** medium
**Created:** 2026-10-13 06:38:11 EDT · **Closed:** 2026-10-24 12:10:32 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-78][1] | Reported on this epic's note #1 (screenshot); diagnosed during its landing as pre-existing, not caused by the cascade |
| related | [bead:bob-cli-pi][2] | Earlier symptom of this same writer: its debounced processFrontMatter count write broke project-promotion anchors; fixed on the promotion side only |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-78/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-pi/README.md

<!-- sase:links:end -->

## Description

Reported by Bryan on epic bob-cli-78 (note #1, screenshot 20261013_061115.png): promoting a task to a project
(Ctrl+Shift+Alt+N / createProjectNoteFromTask) shows "Created project, but project anchors could not be
persisted; source task was kept". Four attempts on the MacBook (vault commits 3b478123, bf9ba3f9, 55c4dd0e,
b1302c0c; sase.md ^foo -> sase_foo.md) all failed the same way; nav 2.30.0 was installed there.

Trigger shape: the source task (a) has a live Task Link under today's open Pomodoro ([[sase#^foo]]), so
applyProjectPromotionBacklinkExpansion runs, and (b) has child bullets that the seed converts into new
resident tasks without block IDs, so the promotion must write "project anchors" (new ^ids) into the freshly
seeded project note with a second, preimage-checked write
(670-plugin-project-files.js ~L170 -> 660 writeProjectPromotionFileChange(createdPath, createdFile,
seedContent, updated)). Any change to the new note between the seed write and that anchor write fails the
preimage check. bob-project-tasks reacts to metadataCache "changed" with a 250 ms debounced
processFrontMatter that adds task_count/open_task_count (the failed notes all carry
task_count: 2 / open_task_count: 2), and Templater opens the new note in an editor (create_new_note_from_template(..., true)),
so the editor path compares editor.getValue() too. Promotions without converted children (no anchors to write)
are unaffected, e.g. job_apply_to_databricks on 2026-10-12.

Reproduction (node harness, scripts/test-navigation-hotkeys-forward-promotion.cjs factory): source sase.md
with "- [*] #task foo bar baz [created::2026-10-13] ^foo" + two tab-indented child bullets, today's daily note
"- [ ] (**0600-0610** [t:: 10m]) — BOB / \t- [[sase#^foo]]", cursorLine on ^foo, and a vault.process wrapper that,
right after the seed write to sase_foo.md, inserts "task_count: 2\nopen_task_count: 2" into its frontmatter
(what bob-project-tasks does). Result: "Created project, but project anchors could not be persisted; source
task was kept". Without the frontmatter change it succeeds ("1 link updated"). Identical results on nav 2.13.0
(2e2ce32), 2.29.0 (ace5733) and 2.30.0 (5d6392e), so this predates bob-cli-78; the anchor-write preimage check
dates from 0b6c847 (2026-10-01).

Fix direction: make the anchor write tolerate unrelated concurrent changes to the brand-new note - e.g. fold
the anchors into the seed write (plan targets inside the seed's vault.process callback) so no second write is
needed, or re-read the note and re-plan anchors against current content (body/line-level preimage instead of
whole-file equality, frontmatter changes ignored) and write through vault.process rather than a lagging editor.
Add the reproduction above as a regression test (both closed-editor and open-editor variants), bump
bob-navigation-hotkeys, build/test/validate, and deploy.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/670-plugin-project-files.js applyProjectPromotionBacklinkExpansion anchor write + 660 writeProjectPromotionFileChange`

Promote a task that has a live Task Link in today's open Pomodoro and child bullets (converted to new residents) while bob-project-tasks is enabled; harness repro in the description injects task_count frontmatter after the seed write.

Task-to-project promotion is unusable for linked tasks with child bullets: the project note is created but the source task is kept and links are not expanded, leaving a duplicate to clean up by hand.

## Notes

[2026-10-24T14:46:20Z · bob-cli-an.6.6.6.5.6.3] Baseline: the existing whole-file preimage check reproduced the reported refusal when task_count/open_task_count frontmatter changed after the project seed; the source task stayed in place. Fix: anchor persistence now rebases only the converted task lines against current content, preserving unrelated note edits and using a path-checked editor transaction or vault process write. Edits to an anchored task line and anchor ID collisions still refuse. Regressions cover closed-editor and open-editor frontmatter writes plus a conflicting task-line edit. Validation: focused promotion harness 13/13; npm run validate passed; final npm test passed 3560/3560; npm run docs:check passed 447 with 1 expected skip. bob-navigation-hotkeys 2.56.4 built and deployed; installed manifest and main.js match the linked source. Remaining: task closure is for the phase lander; no known implementation follow-up.

[2026-10-24T16:10:32Z · bob-cli-an.6.6.6.5.6.land--1] Verified in batch-6 landing: phase .3 source and 3a7368a preserve concurrent frontmatter and re-plan promotion anchors against current content, while conflicting anchored-task edits refuse and keep the source. Regression harness proves both cases. Focused 91/91, full plugin 3560/3560, manifest validation 7/7; deployment recorded by phase. Later source review found no conflicting plugin edits.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-79: Project promotion fails 'project anchors could not be persisted' when a concurrent frontmatter write lands after the seed [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.3][1] | Need the reproduction details and acceptance evidence for the project promotion race | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.land][2] | Batch 6 successor planning by bob-cli-an.6.6.6.5 lander: rank candidate | 1 |
| read-by | [agent:bob-cli-an.6.6.land][3] | Lander bob-cli-an.6.6: rank candidates for the batch-4 successor epic | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-as.6][5] | Compare clean-base full-suite failures with existing reports before recording phase follow-ups | 1 |
| read-by | [agent:research.5y.cld][6] | Check if concurrent frontmatter write is the bob-project-tasks count writer | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-as.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5y.cld/README.md

<!-- sase:referenced-by:end -->
