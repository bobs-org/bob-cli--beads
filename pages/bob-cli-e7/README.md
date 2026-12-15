# Bead: bob-cli-e7 — (( task wikilink picker for Bob Mac Capture

[Bead Pages](../README.md) / bob-cli-e7

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.b3` · **Assignee:** `bob-cli-e7.land`
**Created:** 2026-10-29 17:02:45 EDT · **Closed:** 2026-10-30 15:42:11 EDT
**Plan:** [202610/wikilink\_task\_picker.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/wikilink_task_picker.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/wikilink_task_picker.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/wikilink_task_picker.md

<!-- sase:links:end -->

## Description

Typing `((` anywhere free text is allowed in a Bob Mac Capture draft opens a large, fuzzy, keyboard-first picker over every task in the vault. Choosing a task replaces the `((` token with a valid Obsidian block link such as `[[foo#^bar]]`. A task without a block ID is named first through a prompt prefilled with a good suggested ID. bob-cli owns the trigger grammar, the candidates, the link text, and the ID write; the app only presents them.

## Notes

[2026-10-30T00:15:18Z · bob-cli-e7.land] FOLLOW-UP TRIAGE: Reviewed every note on e7.1 through e7.4. e7.1 #2 and e7.2 #2 are one semantic proposal (seven CLI themes/types assertions), already causally owned by active bob-cli-e6 note #1. Used sase_new_task: same-type and all-type searches, last-week sweeps, active-epic scope review, and audited reads of de/e6/e6.3/e6.16. c0f94390 from e6.3 repairs all seven assertions in source; recorded that evidence on e6. Declined new task and de corroboration because the former duplicates active epic work and the latter has a distinct root cause. No other PROPOSED FOLLOW-UP entries. The missing Mac compilation/render review and newly found wikilink defects are e7 work, not external follow-ups.

[2026-10-30T00:16:08Z · bob-cli-e7.land] LAND AUDIT (remaining work, 2026-10-30): Read epic, all four children and every note, approved plan, CLI commits 30e093ac/53bf3dfa and Mac 031f100/8f303e2 with source. Confirmed history=all and link_form=shortest in discovery/grouping and shared formatter; URL-skipping suggestion path is wired for every caller. Since first epic commit, reviewed CLI 8d7309ff, fe56228f, 2631a1c9, 66ddba93, c0f94390, 41338bcf and Mac d41bb61; type storage/defaults use shared scanners, plain wikilinks feed e8 mention scanning without new grammar, and trailing @@ plus template gating need coexistence regressions. Remaining e7 defects: Mac run https://github.com/bobs-org/bob-mac-capture/actions/runs/40975062017 at 8f303e2 passes lint/build but test compile fails in CaptureWikilinkTaskPanelTests.swift:29,46,63,80 (Swift argument ordering); analogous out-of-order arguments exist in new design fixtures, and no PNG review occurred. The Mac discards Bob picker descriptor/query in picker/chip state and reconstructs marker/removal/caret ranges; closed-token chip query includes closing parentheses. Multiword full-snapshot refetch requires equal end ranges, but Bob intentionally returns a shorter range at the opener: direct-source field-function harness on Follow up ((foo bar returns (10,19) at cursor18 versus (10,15) at cursor12, so chip reopening fails and auto-open keeps a partial filtered pool. The same harness returns None for Follow up ((foo and [existing](url) at cursor15: punctuation after the caret incorrectly suppresses completion. Required UI polish is unfinished (hidden row dimming/grouped Done capsules, Add ID label, colored detail link; shared headers can show Not in a Pomodoro). Plan a medium tale for only these fixes, actual macOS compilation/tests and 20-image visual review, integration regressions, then this epic closeout in the coder turn. Mac SSH timed out; CI remains available. epic-symbols currently empty; neither repo has symvision recipe. Epic has no parent_bead. Do not close or mark plan done until repairs and gates succeed.

[2026-10-30T13:55:16Z · 163--code] IMPLEMENTATION: Root cause was that bob capture-parse omitted (( task spans while Bob Mac Capture opens completion only from Bob-returned spans. bob-cli now uses one shared token scanner for completion and parse spans, reports delimiter/query/delimiter spans, fills gaps around existing spans, and stops unclosed query ranges at punctuation. Mac Capture gates completion and delimiter paint from those spans, with generated parse fixtures including older Bob output. Landing tale step 1 unclosed punctuation boundary fix and step 3 candidate initializer argument ordering fix are included. Keep wikilink_task_spans and completion_field_at on the shared scanner; token boundary edits should retain the char-boundary invariant test. Do not close this epic or mark either plan done.

[2026-10-30T15:11:37Z · 163--5] VERIFICATION (wikilink task parse spans tale): bob-cli just check reports only the known note-snapshot prose-table failure already tracked by bob-cli-87; bob-cli docs-check passed. Mac Capture portable-check passed, but hosted CI at run 41071150754 found task-panel failures and the Mac docs-check found generated glossary drift; those gates are being repaired and rerun. Root cause remains missing bob capture-parse task spans plus the Mac completion gate. The shared scanner change covers parse spans and completion fields, with landing-tale boundary step 1 and candidate argument-order compile repair from step 3 included; later boundary edits must keep wikilink_task_spans and completion_field_at on the shared scanner with the invariant green.

[2026-10-30T15:40:45Z · 163--6] FINAL VERIFICATION (wikilink task parse spans tale): bob-cli just check still reports only the known note-snapshot prose-table failure tracked by bob-cli-87; bob-cli docs-check passes. The Mac scratch bundle build and just typecheck-tests pass. Mac Capture docs-check passes with BOB_CLI_DIR pointed at this bob-cli checkout, and portable-check passes. Hosted macOS CI run 41079633396 at SHA 75017f6434b0c7ccfeec46492dced10370c600bb passes Swift formatting and build; all wikilink task tests pass, while the overall Test step remains red on the same four unrelated failures: old-Bob dependency warnings, configured-theme order, and relation cancel row label. Both repository diffs were reviewed and both git diff --check commands pass. Keep bob-cli-e7 and both plans open.

[2026-10-30T17:33:34Z · bob-cli-ee.land] DISCOVERED ISSUE / INTEGRATION OWNERSHIP: During bob-cli-ee landing, isolated-vault installed bob 0.4.0 returns capture-parse task_type at bytes 16..18 for Follow up ((foo t:, but capture-complete at byte 18 returns wikilink_task with query foo t:. On current master 7414d3bc, capture_complete/engine.rs checks capture_task_wikilinks before capture_language fields, while 4b4a4a34 fill_span_gaps preserves the type-marker span. bob-cli-ee's remaining-work tale owns this t:-specific integration. Preserve the shared wikilink scanner and its byte-boundary invariant; completion and paint must agree at the marker without breaking ordinary (( queries. No separate task filed; e7 remains open for its own landing.

[2026-10-30T18:33:45Z · 163.f0--2] PROGRESS (wikilink closeout, 2026-10-30): Fixed e7-caused wikilink test failure testClosedChipReopenSeedsBobQuery - single Escape only cleared filter, chip needs double Escape; fixed test to double-escape. Old-Bob fixture regression repaired (fake-bob *-old route omits blocked_task/relation_to_from/wikilink replacements); CI 41102288270 shows old-Bob tests passing, no wikilink failures except the fixed test. Threaded Bob picker contract (marker_range/trigger_removal_range/query, cursor_after, opener-only refetch) and UI polish (hidden subdued, Done/Cancelled capsules, Add ID, link-colored action, section subtitles) in working tree. Render review: downloaded 20 wikilink-task PNGs from 41102288270; header/footer correct in light/dark at 760/620, footer action link-colored; middle rows blank and filter shows yellow NSView placeholder - identical on successful base run 41094099800, so harness limitation, no new visual regression. Checks: bob-cli docs-check passed, mac portable-check passed (1781 tests), mac docs-check with BOB_CLI_DIR passed; bob-cli just check hit flaky install_glyphs (Text file busy, passes on retry). Triage: filed bob-cli-eo (ci, small, ready) for pomodoro-theme copy mismatch; dz owns relation-cancel failure. Remaining: Mac panel trailing-template case, missing panel tests, docs accuracy pass, CI recheck, then close. -r Record wikilink closeout progress before CI recheck

[2026-10-30T19:16:28Z · 163.f0--3] PROGRESS (wikilink closeout, 2026-10-30): Panel tests completed (28 in CaptureWikilinkTaskPanelTests): second-paren burst auto-open, multiword chip reopen seeding Bob query, Cancelled id-less allow-closed, filter clearing from local pool, missing-replacement no-op, Escape filter restoration, invalid block-ID prompt error, trailing-@@@ coexistence. fake-bob gained Follow up ((s @@ parse/complete branches (replacement 10,13; marker 10,12). bob-cli trailing-template test passes. Gates green: sase tool run check exit 0, just docs-check pass, mac portable-check 1781 pass, mac docs-check with BOB_CLI_DIR pass. CI 41108051532: no wikilink/old-Bob failures; only dz relation-cancel and eo theme-copy remain. Render spot-check of latest fixtures: headers/footers correct light/dark at 760/620; blank middle rows are the known harness limitation, identical on base. docs/capture.md and mac wikilink-completion.md verified accurate against engine.rs (marker==replacement, trigger=start+1..end, query excludes ))); no doc edits. symvision absent in both repos. CI re-round for the new tests launching next. -r Record wikilink closeout verification progress before CI recheck

[2026-10-30T19:42:11Z · 163.f0--4] CLOSEOUT (wikilink closeout tale, 2026-10-30): All landing-tale repairs verified, closing per plan 202610/wikilink_picker_land_closeout.md. Defects repaired: (1) multiword full-pool refetch now matches on opener start, not end-offset equality; (2) closed-token chip reopen seeds Bob query, no parens; (3) descriptor ranges (marker_range, trigger_removal_range) threaded through wikilinkTask context and applied verbatim, no reconstructed ranges; (4) caret placed at candidate cursor_after on accept. Fixture regression cause: e7.3 commit 031f100 added blocked_task/relation_to_from/wikilink replacements to fake-bob generic capture-task-id branch, so *-old block IDs stopped showing too-old upgrade copy; repaired by routing *-old to a pre-e7.3-shaped response (keeps dependency/complete replacements). Compliance: history=all and link_form=shortest per epic decisions; thin-client rule holds (decisions:mac-capture-is-a-thin-client) - Bob owns grammar/candidates/ranges/replacements, Swift only presents and filters locally. Drift review: since bob-cli a844d3e1 only gcal commits 18d3f97a/7254e106 landed (no capture impact); since mac ef07ce2 no commits landed. Gates: bob-cli trailing-template coexistence test passes (cargo test ok), git diff --check clean in both repos, mac portable-check 1781 pass and docs-chec

… and 1365 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-e7.1](bob-cli-e7.1.md) | Block-ID suggestions skip link URLs | ✓ closed | small | 2026-10-29 | 1 | 1 |
| [bob-cli-e7.2](bob-cli-e7.2.md) | bob-cli wikilink\_task completion contract | ✓ closed | medium | 2026-10-29 | 1 | 1 |
| [bob-cli-e7.3](bob-cli-e7.3.md) | Mac Task Wikilink Picker | ✓ closed | medium | 2026-10-29 | 1 | 1 |
| [bob-cli-e7.4](bob-cli-e7.4.md) | Mac picker design review and docs | ✓ closed | small | 2026-10-29 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-e7: (( task wikilink picker for Bob Mac Capture [closed]"]
    n1["bob-cli-e7.1: Block-ID suggestions skip link URLs [closed]"]
    n2["bob-cli-e7.2: bob-cli wikilink_task completion contract [closed]"]
    n3["bob-cli-e7.3: Mac Task Wikilink Picker [closed]"]
    n4["bob-cli-e7.4: Mac picker design review and docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-e7.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-e7.1.md) | [bob-cli-e7.1](bob-cli-e7.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-e7.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-e7.2.md) | [bob-cli-e7.2](bob-cli-e7.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-e7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-e7.3/README.md) | [bob-cli-e7.3](bob-cli-e7.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-e7.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-e7.4/README.md) | [bob-cli-e7.4](bob-cli-e7.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`30e093a`](https://github.com/bobs-org/bob-cli/commit/30e093ac9f8742c39575de476a7a9cf23b927602) | fix(capture): skip URLs in block-ID suggestions | [bob-cli-e7.1](bob-cli-e7.1.md) | 2026-10-29 17:41:28 EDT |
| bob-cli | [`53bf3df`](https://github.com/bobs-org/bob-cli/commit/53bf3dfaddc8d30aec4a0dd539dd1d3d281d2e9d) | feat(capture): add wikilink\_task (( completion contract | [bob-cli-e7.2](bob-cli-e7.2.md) | 2026-10-29 18:09:17 EDT |
| bob-mac-capture | [`bob-mac-capture@031f100`](https://github.com/bobs-org/bob-mac-capture/commit/031f100f52fbb2bfc758d28b5334886e4a9d02e0) | feat(mac-capture): add (( task wikilink picker | [bob-cli-e7.3](bob-cli-e7.3.md) | 2026-10-29 19:03:51 EDT |
| bob-mac-capture | [`bob-mac-capture@8f303e2`](https://github.com/bobs-org/bob-mac-capture/commit/8f303e256852449df00ad06e4aab91c5cf8b6ea2) | feat(mac-capture): review Task Wikilink picker design and document it | [bob-cli-e7.4](bob-cli-e7.4.md) | 2026-10-29 19:43:28 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:163--6][1] | Append final verification outcomes to the open wikilink task parser epic | 1 |
| read-by | [agent:163.f0--4][2] | wikilink closeout: need epic status and close requirements | 3 |
| read-by | [agent:bob-cli-e7.3][3] | need parent epic status and plan context | 1 |
| read-by | [agent:bob-cli-e7.4][4] | epic decisions and scope | 1 |
| read-by | [agent:bob-cli-e8.land][5] | Check whether the wikilink_task epic overlaps mention integration | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.163.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.163.f0.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e7.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e7.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e8.land/README.md

<!-- sase:referenced-by:end -->
