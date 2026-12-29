# Bead: bob-cli-19k.1 — Quiet spellcheck for the capture panel

[Bead Pages](../README.md) / [bob-cli-19k](README.md) / bob-cli-19k.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.plan.md) · **Assignee:** `bob-cli-19k.1.land`
**Created:** 2026-12-28 11:36:59 EST · **Closed:** 2026-12-29 01:25:21 EST
**Plan:** [202612/capture\_panel\_spellcheck.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_spellcheck.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_panel_spellcheck.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_spellcheck.md

<!-- sase:links:end -->

## Description

The Mac capture panel underlines likely typos in the draft and fixes the nearest one with Command-semicolon, while macOS never rewrites a draft and Return captures exactly as it does today.

## Notes

[2026-12-29T06:25:21Z · bob-cli-19k.1.land] Verified by the land agent on 2026-12-29. All six phases are done, and the reviewer decisions were followed: text replacements off, marks on at launch, recipes not checked, no pause mark, no decision or other memory note edited.

Commits read: bob-cli b2cb57cf7 and d8858d4d6; bob-mac-capture 18446182, 68a854b6, b155956a and c3fe8f14.

Checked:
- bob 0.10.0+348.g7191b19 on athena lists the right words for the plan's sample draft and for recipe, link, code, struck, CRLF, accent, emoji and template drafts. `bob capture-lexicon` gave 6,645 sorted unique words from the live vault in 0.16 s with no warnings.
- bob-cli CI passed on master e1c2fae23. Its macOS workflow is red only for bob-cli-14e, which is older than this epic.
- Mac: run 52449613788 passed every step on tree d29b0bcc, the exact tree of c3fe8f14. The master run for that commit (52458934494) went red on two known flakes, bob-cli-16x and bob-cli-171. Its spelling and underline tests all passed.

Integration: read every commit since the epic began in both repositories. None needed a change. The parser, template, Agent Log and vault root commits leave the word ranges right, and the Mac capacity rows (0be6f3cf) share only the panel-show hook. Master builds with both; its tests were still running at close (run 52462838730).

Proposed follow-ups:
- Template shelf flake (.1 note 2): already fixed by 35805ee2.
- bench_capture on the live vault (.2 note 3): added to bob-cli-14o.
- Joined words marked by the guard (.4 note 2): no task. It works as the plan says, and the plan already sets when to look again. Told Bryan.
- Similar tasks strip and real arrow keys (.5 note 2): confirmed the key flags on the Mac, found the same check in 10 more handlers, filed bob-cli-1a1.
- Copy-sequence flake (.6 note 1): added to bob-cli-14r.
- Shift-Left flake (.6 note 4): added to bob-cli-171.

Closed bob-cli-12n with 18446182. No NO COMMIT notes and no epic symbols; the justfile has no symvision recipe.

Not checked: nobody has tried this by hand in the running app. Bryan's six steps are in the plan under Landing.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-19k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-19k.1.land/README.md) | [bob-cli-19k.1](bob-cli-19k.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@9711e72`](https://github.com/bobs-org/bob-cli--plans/commit/9711e7252ad9101d6ad5f6b47ef8a6492d4ba19d) | chore(plans): mark the capture panel spellcheck epic done | [bob-cli-19k.1](bob-cli-19k.1.md) | 2026-12-29 01:26:14 EST |
