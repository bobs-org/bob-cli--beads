# Bead: bob-cli-19i.1 — Walk reading tasks in their own REF group, right after REVIEW

[Bead Pages](../README.md) / [bob-cli-19i](README.md) / bob-cli-19i.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19i--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.md) · **Assignee:** `bob-cli-19i.1.land`
**Created:** 2026-12-28 11:12:53 EST · **Closed:** 2026-12-29 00:24:14 EST
**Plan:** [202612/ref\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_review_group.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_review_group.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_review_group.md

<!-- sase:links:end -->

## Description

Due reading tasks walk together in a REF group right after REVIEW in the morning review, so reports can close with the work they were for before Bryan reaches them. The same rows are due as before and each row keeps its usual answers.

## Notes

[2026-12-29T05:24:14Z · bob-cli-19i.1.land] VERIFIED. All five phases are complete, and stale_refs = ref is what shipped. Read the source and commits: bob-cli 2249c1480, 512bc9be9, 676f54067; bob-plugins 229b939a, c14997c0; bob-mac-capture 1035dfcb.
- Both engines apply REF last, after GMAIL and REVIEW. The mail and agent lookups use the tier from before REF. RF1-RF14 vectors are byte-identical in both repos.
- Live queue, read-only: schema 19, order GMAIL, NEW, REF, with 12 REF rows. bob walks agrees on 15 due.
- bob-plugins 36f40096: 15,581 unit tests pass, 0 fail; validate and docs:check pass. The task-tags test, run apart, hit its known 300 s timeout. 4 timing tests missed their limits; 3 of them also fail at the pre-epic commit, and the fourth (tree index) is code this epic does not touch.
- Looked at the REF footer renders at 1100 px in light and dark, and at 460 px in dark. The only failed preview checks are the 12 known n-create ones.
- bob-cli CI is green at da31297bd. No local just check: this landing changes no bob-cli file. The Mac commit's own CI run got no macOS runner; later master runs 52395687182 and 52428653010 include it and pass.
- athena, apollo and mac all have the new bob and both plugins.
- Memory edits are the five authorized notes. The same commit also refreshed the generated sase_beads.md, task_types.json and memory indexes.

INTEGRATED. Checked the commits since 2249c1480 in bob-cli and since 1054c0df in bob-plugins (Agent Log, vault root name, templates, spelling words, machine capacity). None conflicts with REF. Fixed two leftovers in bob-plugins: a code comment that listed the commitment groups without REF, and a preview title that said eleven groups. Not deployed, because another agent's uncommitted Navigation Hotkeys build is in the vault and the change there is only a comment.

FOLLOW-UPS, none caused by this epic:
- 1.1 #2 prose test uses the real vault lock: new task bob-cli-19z.
- 1.1 #3 completion deadline test: noted on active epic bob-cli-3j.
- 1.1 #4 Text file busy: +1 on bob-cli-5l.
- 1.2 #1 task-tags text: +1 on bob-cli-18x, and on bob-cli-10f for the timeout.
- 1.3 #1 Swift 6.4 fixture path on Linux: new task bob-cli-1a0.
- 1.4 #1 n-create preview checks: +1 on bob-cli-sh.
- Timing limits: +1 on bob-cli-pg, bob-cli-w5, bob-cli-vi and bob-cli-vq.
No proposal was declined. No epic-symbol entries. This repo has no just symvision recipe.

[2026-12-29T05:29:13Z · bob-cli-19i.1.land] CORRECTION to the close note: the Navigation Hotkeys comment fix is deployed on apollo after all. The other agent's build landed as bob-plugins e58ba042, so I rebuilt on top of it and synced without -F. On that tree validate passes and so do all 763 review, freshness, close-after and Task Card stage tests.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19i.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.land/README.md) | [bob-cli-19i.1](bob-cli-19i.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d484d06`](https://github.com/bobs-org/bob-plugins/commit/d484d06f478a54ea865b77171f0a89c68b9a7a7d) | docs(navigation): name REF in the last two lists of review groups | [bob-cli-19i.1](bob-cli-19i.1.md) | 2026-12-29 00:29:54 EST |
| bob-cli--plans | [`bob-cli--plans@42959dd`](https://github.com/bobs-org/bob-cli--plans/commit/42959dd740b0421fe918f5cb6be111b5a851b030) | docs(plans): mark the REF review group plan done | [bob-cli-19i.1](bob-cli-19i.1.md) | 2026-12-29 00:30:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19i.1.2][1] | Need epic notes and sibling phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.2/README.md

<!-- sase:referenced-by:end -->
