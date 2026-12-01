# Bead: bob-cli-s8 — Gap Time: see and shrink the untracked time inside each day

[Bead Pages](../README.md) / bob-cli-s8

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.6u.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.6u.linker.w0.md) · **Assignee:** `bob-cli-s8.land`
**Created:** 2026-11-30 04:07:06 EST · **Closed:** 2026-12-01 04:06:17 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/gap_time.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md

<!-- sase:links:end -->

## Description

Every day's untracked time — the minutes between the first Pomodoro's start and the last one's end that no session covers — becomes Gap Time: one bob-computed, read-only measure with a live open gap, painted as the same calm day ribbon (sessions as beads, gaps as bare thread) in the Day Strip, period Stats Strips, the Stats Dash, the capture panel's idle view, and the menu bar; every gap carries a clock-pinned x= fill token that records the whole gap in one capture, so tracked time can actually rise.

## Notes

[2026-12-01T02:17:23Z · bob-cli-sg.land] DISCOVERED ISSUE: bob-cli-sg land independently ran just docs-check on clean bob-cli 8f6d648e, ToolRun 2ef3bfea618d3aa6006ed750ce114dd7. Lint, generated drift, strict build, published URLs, offline links, and edit links pass; search smoke fails 1/141 cases: query ~note:block-id||label is indexed at reference/capture-syntax/#overloaded-markers and task-relations/#rv6-capture-grammar, not the expected /reference/capture-syntax/#tilde-link. The failing query/expectation was added by s8.6 commit 8f6d648e; the #tilde-link section needs a literal searchable spelling consistent with the token-index gate, or an equivalent coordinated correction. This is caused by the active s8.6 documentation repair, not sg newline edits. Prior bob-cli-fo concerns four different missing-query literals and is not a duplicate. No new task. Evidence: file:explicit:5aece78308a17bf65ba37151.

[2026-12-01T09:06:17Z · bob-cli-s8.land] LAND VERIFICATION (bob-cli HEAD cf982147 + this lander's generated-docs regen).

Scope: read the epic, its note, all 12 phases plus nested epic s8.3.1 and its notes, plan:202611/gap_time.md, and the reviewer DECISIONS. Source and commits checked in all four repos:
- bob-cli b84f9404..cf982147 (22 epic commits): day_span engine with interval/adapter/compute/catalog/schema/stretch modules, vectors, and docs/gap-time.md; settle uses EventSpan::buffered; x=~HHMM clock pins with whole-gap fills, and fill tokens that never consume placeholders; offclock_fills=links honored (retained links pick [off::], with no task-free marker); span kind with gaps/coverage appended after sessions and kept out of default_overview; day_spans/gap_time/open-past health; capture-pomodoros day_span and pomodoro --gaps; periods FACT_IDS has six facts with gaps, plus charts.when and briefs.
- bob-plugins f488a4c8/bacf5d52/7e21b8da/243c4f3d: the stats canonical.json fixture was regenerated with gap_time, day_spans, gaps, and coverage (the s8.4 downstream ask). bob plugins sync --dry-run shows 34 plugins unchanged, so the vault is current.
- bob-mac-capture 992e1a21/f7edfbd6/6895f89a/03fd884b: master bab65923 macOS CI run 46553252096 is green.
- chezmoi 8845ddc9 (Hammerspoon --gaps) and fa5f43af (overview [worked, gaps, coverage, done]).
- Memory cf982147: glossary:gap-time, four surface strands, four decisions, and superseded-in-part marks with back-links on idle-capture-shows-ledger-agenda and ended-off-clock-events-settle, all within the authorized set.
Live smoke: installed bob 0.6.0 prints [GAPS 485m 35%] for 2026-11-29 on apollo and on the Mac.

Integration: reviewed the 51 non-epic commits since b84f9404. The stats vault cache (68f96b62) caches now-independent span_rows/open_timed and serializes the day_span adapter types. The tick gate (b54acddf) moved settle's ended filter below the next_boundary calculation but kept it (end_min <= now_min). homes.rs and past.rs reuse day_span::interval, and no duplicate parser exists. Cache, relations, and MOVED work flows through shared helpers. Epic-caused fix: cf982147 left docs/reference/glossary.md and docs/develop/decisions.md stale, so just docs-check failed on generated drift; I ran just docs-gen (diff contains only the epic's strands and records).
Gates: just check passed at cf982147 (13,841 tests, 0 failed). After the regen, just docs-check passed every implemented gate, including word budgets and search smoke. The epic note #1 search-smoke regression from 8f6d648e was fixed by 4fe01f61. Word counts: json-outputs 5998, capture-panel 5995, protocol 5992. No just check-full was run.

Follow-up triage:
1. s8.1#2 meetings time-bomb (bob-cli-s7): fixed by guard_now() in 0ce0766a and passes in just check. No new +1; I noted the fix on s7.
2. s8.4#1, s8.5#2, s8.7#1 unused BTreeSet in moved_tests.rs: fixed by 883e4d53. Declined.
3. s8.4#1, s8.5#1, s8.7#3, s8.10#1, s8.11#1 docs word budgets: bob-cli-jz is closed, the pages were trimmed (93784f45 and mac 03fd884b), and all are now under the cap. Declined; I noted the json-outputs status on bob-cli-s2.
4. s8.7#2 preview 2-roots-at-410px: duplicate; +1 on bob-cli-g0.
5. s8.7#4 september_shaped_vault_finishes_fast flake: duplicate; +1 on bob-cli-gz.
6. s8.10#2 Linux swiftformat lint: declined because no failure reproduces. On athena, Swift 6.0.3 swift format lint at bab65923 exits 0, and macOS CI is green with the same 9,402 non-fatal repo-wide warnings (a few of them in the epic's CaptureAgendaDayRibbonView). That is format debt, not a defect.
7. s8.11 deploy: the Mac's chezmoi source is 3 commits behind origin, so the Hammerspoon Gap Time lines and the overview opt-in are not applied yet. Apply also runs daily side-effect scripts (nvim build, crontab sync, Hammerspoon restart), so I proposed chezmoi update -a --force on the Mac as a confirmation gate for Bryan instead of running it.
epic-symbols: none. The justfile has no symvision recipe.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-s8.1](bob-cli-s8.1.md) | bob-cli: the pure day-span engine, shared interval primitive, vectors, and the Gap Time contract | ✓ closed | large | 2026-11-30 | 1 | 2 |
| [bob-cli-s8.10](bob-cli-s8.10.md) | bob-mac-capture: the idle agenda day ribbon row | ✓ closed | large | 2026-11-30 | 1 | 4 |
| [bob-cli-s8.11](bob-cli-s8.11.md) | chezmoi: Hammerspoon Gap Time lines and a truthful phi anchor | ✓ closed | medium | 2026-11-30 | 1 | 2 |
| [bob-cli-s8.12](bob-cli-s8.12.md) | memory: Gap Time glossary strand, strand corrections, and decision records | ✓ closed | small | 2026-11-30 | 1 | 1 |
| [bob-cli-s8.2](bob-cli-s8.2.md) | bob-cli: settled off-clock events occupy their buffered span | ✓ closed | small | 2026-11-30 | 1 | 1 |
| [bob-cli-s8.3](bob-cli-s8.3.md) | bob-cli: x= clock pins (~HHMM), whole-gap picker rows, fill tokens, and off-clock fills | ✓ closed | large | 2026-11-30 | 1 | 0 |
| [bob-cli-s8.4](bob-cli-s8.4.md) | bob-cli: span metric kind (gaps, coverage), day\_spans JSON, and the open-past-row lint | ✓ closed | large | 2026-11-30 | 1 | 1 |
| [bob-cli-s8.5](bob-cli-s8.5.md) | bob-cli: day\_span on capture-pomodoros --tasks and bob pomodoro --gaps | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-s8.6](bob-cli-s8.6.md) | bob-cli: Gaps period fact, pooled coverage, When chart data, briefs, and cross-surface parity | ✓ closed | large | 2026-11-30 | 1 | 6 |
| [bob-cli-s8.7](bob-cli-s8.7.md) | bob-plugins: Day Strip GAPS fact, live day ribbon, and click-to-copy fills | ✓ closed | large | 2026-11-30 | 1 | 2 |
| [bob-cli-s8.8](bob-cli-s8.8.md) | bob-plugins: period Gaps fact, coverage hint, and the When chart view | ✓ closed | large | 2026-11-30 | 1 | 4 |
| [bob-cli-s8.9](bob-cli-s8.9.md) | bob-plugins: Stats Dash coverage and gaps tiles, span bars, Gap time panels, and overview opt-in | ✓ closed | large | 2026-11-30 | 1 | 3 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s8: Gap Time: see and shrink the untracked time inside each day [closed]"]
    n1["bob-cli-s8.1: bob-cli: the pure day-span engine, shared interval primitive, vectors, and the Gap Time contract [closed]"]
    n2["bob-cli-s8.10: bob-mac-capture: the idle agenda day ribbon row [closed]"]
    n3["bob-cli-s8.11: chezmoi: Hammerspoon Gap Time lines and a truthful phi anchor [closed]"]
    n4["bob-cli-s8.12: memory: Gap Time glossary strand, strand corrections, and decision records [closed]"]
    n5["bob-cli-s8.2: bob-cli: settled off-clock events occupy their buffered span [closed]"]
    n6["bob-cli-s8.3: bob-cli: x= clock pins (~HHMM), whole-gap picker rows, fill tokens, and off-clock fills [closed]"]
    n7["bob-cli-s8.3.1: Clock-pinned Gap Time fills [closed]"]
    n8["bob-cli-s8.3.1.1: Execute clock-pinned past recordings without consuming placeholders [closed]"]
    n9["bob-cli-s8.3.1.2: Link existing tasks into past recordings and stamp their clock [closed]"]
    n10["bob-cli-s8.3.1.3: Complete clock pins and existing-task fill lineups [closed]"]
    n11["bob-cli-s8.3.1.4: Publish executable day-span fills and finish the capture contract [closed]"]
    n12["bob-cli-s8.4: bob-cli: span metric kind (gaps, coverage), day_spans JSON, and the open-past-row lint [closed]"]
    n13["bob-cli-s8.5: bob-cli: day_span on capture-pomodoros --tasks and bob pomodoro --gaps [closed]"]
    n14["bob-cli-s8.6: bob-cli: Gaps period fact, pooled coverage, When chart data, briefs, and cross-surface parity [closed]"]
    n15["bob-cli-s8.7: bob-plugins: Day Strip GAPS fact, live day ribbon, and click-to-copy fills [closed]"]
    n16["bob-cli-s8.8: bob-plugins: period Gaps fact, coverage hint, and the When chart view [closed]"]
    n17["bob-cli-s8.9: bob-plugins: Stats Dash coverage and gaps tiles, span bars, Gap time panels, and overview opt-in [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n6 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n7 --> n11
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n0 --> n15
    n0 --> n16
    n0 --> n17
    n1 -.-> n6
    n2 -.-> n4
    n3 -.-> n4
    n5 -.-> n4
    n6 -.-> n12
    n6 -.-> n13
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n11
    n12 -.-> n14
    n12 -.-> n15
    n13 -.-> n2
    n13 -.-> n3
    n13 -.-> n14
    n14 -.-> n16
    n15 -.-> n16
    n16 -.-> n17
    n17 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.1.md) | [bob-cli-s8.1](bob-cli-s8.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-s8.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.10.md) | [bob-cli-s8.10](bob-cli-s8.10.md) | 4 |
| [bbugyi200.apollo.bob-cli-s8.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.11/README.md) | [bob-cli-s8.11](bob-cli-s8.11.md) | 2 |
| [bbugyi200.apollo.bob-cli-s8.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.12/README.md) | [bob-cli-s8.12](bob-cli-s8.12.md) | 1 |
| [bbugyi200.apollo.bob-cli-s8.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.2/README.md) | [bob-cli-s8.2](bob-cli-s8.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-s8.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.3.md) | [bob-cli-s8.3](bob-cli-s8.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-s8.3.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.3.1.1/README.md) | [bob-cli-s8.3.1.1](bob-cli-s8.3.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-s8.3.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.3.1.2/README.md) | [bob-cli-s8.3.1.2](bob-cli-s8.3.1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-s8.3.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.3.1.3/README.md) | [bob-cli-s8.3.1.3](bob-cli-s8.3.1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-s8.3.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.3.1.4/README.md) | [bob-cli-s8.3.1.4](bob-cli-s8.3.1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-s8.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.3.1.land.md) | [bob-cli-s8.3.1](bob-cli-s8.3.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-s8.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.4.md) | [bob-cli-s8.4](bob-cli-s8.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-s8.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.5.md) | [bob-cli-s8.5](bob-cli-s8.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-s8.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.6.md) | [bob-cli-s8.6](bob-cli-s8.6.md) | 6 |
| [bbugyi200.apollo.bob-cli-s8.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.7.md) | [bob-cli-s8.7](bob-cli-s8.7.md) | 2 |
| [bbugyi200.apollo.bob-cli-s8.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.8.md) | [bob-cli-s8.8](bob-cli-s8.8.md) | 4 |
| [bbugyi200.apollo.bob-cli-s8.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.9.md) | [bob-cli-s8.9](bob-cli-s8.9.md) | 3 |
| [bbugyi200.apollo.bob-cli-s8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.land/README.md) | [bob-cli-s8](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b84f940`](https://github.com/bobs-org/bob-cli/commit/b84f9404ac709fa8074a0a5409e98c08ca123351) | feat(settle): settle events on buffered span via EventSpan::buffered | [bob-cli-s8.2](bob-cli-s8.2.md) | 2026-11-30 04:34:34 EST |
| bob-cli | [`56e7e16`](https://github.com/bobs-org/bob-cli/commit/56e7e161261d0cde8296e49690c86b09e4fe8c54) | feat(day-span): add pure Gap Time engine, conformance vectors, and contract | [bob-cli-s8.1](bob-cli-s8.1.md) | 2026-11-30 05:36:03 EST |
| bob-cli | [`308a71e`](https://github.com/bobs-org/bob-cli/commit/308a71e9d9297b8dcd960425798b15a74a23dfca) | fix(day-span): collapse let-chains for fmt and collapsible-if gates | [bob-cli-s8.1](bob-cli-s8.1.md) | 2026-11-30 06:30:04 EST |
| bob-cli | [`8660031`](https://github.com/bobs-org/bob-cli/commit/866003139611ad704e7dfe212564a0b677e52772) | feat(capture): execute four-digit clock-pinned past recordings | [bob-cli-s8.3.1.1](bob-cli-s8.3.1.1.md) | 2026-11-30 07:53:29 EST |
| bob-cli | [`5f053ae`](https://github.com/bobs-org/bob-cli/commit/5f053ae034bb275c3009ec97e35a6df5a457e050) | feat(capture): link tasks to past recordings | [bob-cli-s8.3.1.2](bob-cli-s8.3.1.2.md) | 2026-11-30 09:04:20 EST |
| bob-cli | [`e726d46`](https://github.com/bobs-org/bob-cli/commit/e726d467e576e9145c5406423f50d27d19ed370e) | feat(capture): complete whole-gap clock pins and x= link tails | [bob-cli-s8.3.1.3](bob-cli-s8.3.1.3.md) | 2026-11-30 13:38:02 EST |
| bob-cli | [`392d62e`](https://github.com/bobs-org/bob-cli/commit/392d62ed67e2003a61b4be261891b1edfd2422a3) | feat(day-span): publish executable gap fill tokens | [bob-cli-s8.3.1.4](bob-cli-s8.3.1.4.md) | 2026-11-30 14:52:14 EST |
| bob-cli | [`07e03f7`](https://github.com/bobs-org/bob-cli/commit/07e03f79c97c3b03f381453932e00db582c5c91e) | fix(capture): complete clock-pinned past fill contract | [bob-cli-s8.3.1](bob-cli-s8.3.1.md) | 2026-11-30 16:28:27 EST |
| bob-cli--plans | [`bob-cli--plans@6f8e387`](https://github.com/bobs-org/bob-cli--plans/commit/6f8e387be7ca45925bd75924a559f14f932a6afd) | docs(plans): mark clock-pin fill plan complete | [bob-cli-s8.3.1](bob-cli-s8.3.1.md) | 2026-11-30 16:29:41 EST |
| bob-cli | [`8f14d09`](https://github.com/bobs-org/bob-cli/commit/8f14d096b49fca654109c4c89509cae74b12d6b9) | feat(gap-time): add day-span capture and idle gaps | [bob-cli-s8.5](bob-cli-s8.5.md) | 2026-11-30 16:58:51 EST |
| bob-cli | [`f5d2b76`](https://github.com/bobs-org/bob-cli/commit/f5d2b765fa7fe2b4858bd4894fff0e97f079c2ec) | docs(gap-time): document the Hammerspoon Gap Time menu-bar surface | [bob-cli-s8.11](bob-cli-s8.11.md) | 2026-11-30 17:24:02 EST |
| chezmoi | [`chezmoi@8845ddc`](https://github.com/bbugyi200/dotfiles/commit/8845ddc97a35a5a692ac10a94fe9fd67638132d6) | feat(hammerspoon): show Gap Time in the Pomodoro menu bar | [bob-cli-s8.11](bob-cli-s8.11.md) | 2026-11-30 17:25:10 EST |
| bob-cli | [`a0fa146`](https://github.com/bobs-org/bob-cli/commit/a0fa1463985757616576cdcc8c54cb8de647a8c0) | docs(gap-time): describe Capture panel day ribbon | [bob-cli-s8.10](bob-cli-s8.10.md) | 2026-11-30 17:41:29 EST |
| bob-mac-capture | [`bob-mac-capture@992e1a2`](https://github.com/bobs-org/bob-mac-capture/commit/992e1a211441312d279d7036372e52051713ff84) | feat(agenda): paint idle day ribbon with tick and folds | [bob-cli-s8.10](bob-cli-s8.10.md) | 2026-11-30 17:42:19 EST |
| bob-cli | [`0eef605`](https://github.com/bobs-org/bob-cli/commit/0eef6055f3509e2c5e01e0e105d5db8681e06df8) | feat(stats): report Gap Time, day spans, and open-past health | [bob-cli-s8.4](bob-cli-s8.4.md) | 2026-11-30 18:04:58 EST |
| bob-mac-capture | [`bob-mac-capture@f7edfbd`](https://github.com/bobs-org/bob-mac-capture/commit/f7edfbd68a96dbcbd4ff4d8275f366a0b3bb5e9d) | fix(agenda): paint gap hairline with tertiary label color | [bob-cli-s8.10](bob-cli-s8.10.md) | 2026-11-30 18:15:59 EST |
| bob-mac-capture | [`bob-mac-capture@6895f89`](https://github.com/bobs-org/bob-mac-capture/commit/6895f89ae368ef90b880e30ffd6b4745ebd9470d) | fix(agenda): pin day-ribbon measured and rendered heights to planner totals | [bob-cli-s8.10](bob-cli-s8.10.md) | 2026-11-30 18:35:06 EST |
| bob-cli | [`16c16f6`](https://github.com/bobs-org/bob-cli/commit/16c16f6985ba33f55a48e083924edbc8d6456b69) | feat(periods): add Gap Time reports and briefs | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 18:54:13 EST |
| bob-cli | [`ced61d5`](https://github.com/bobs-org/bob-cli/commit/ced61d55176a6aaaec052efd9b272d6d5badab48) | test(periods): fix Gap Time integration fixtures | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 19:18:29 EST |
| bob-cli | [`82d39c1`](https://github.com/bobs-org/bob-cli/commit/82d39c103eacc29aee10e51c945aadb70dc46ce5) | docs(stats): Day Strip GAPS fact, shared ribbon contract and budgets, day\_ribbon config, Gap Time Obsidian surface | [bob-cli-s8.7](bob-cli-s8.7.md) | 2026-11-30 19:57:15 EST |
| bob-plugins | [`bob-plugins@f488a4c`](https://github.com/bobs-org/bob-plugins/commit/f488a4c8ad6d4b8543e7762b773bf9daa7d34d68) | feat(day-strip): GAPS fact, shared day ribbon with live clock and copy fills, day\_ribbon toggle | [bob-cli-s8.7](bob-cli-s8.7.md) | 2026-11-30 19:58:40 EST |
| bob-cli | [`93784f4`](https://github.com/bobs-org/bob-cli/commit/93784f454737ded6735f58fe664c2841dbd4b5b7) | docs(reference): trim pages to meet word budgets | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 20:09:28 EST |
| bob-mac-capture | [`bob-mac-capture@03fd884`](https://github.com/bobs-org/bob-mac-capture/commit/03fd884b1811ce873f74438efa3da30c82bf2700) | docs(mac-capture): trim references to meet site budget | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 20:10:21 EST |
| bob-cli | [`8f6d648`](https://github.com/bobs-org/bob-cli/commit/8f6d648edffb2261671beb202142e059896a0109) | docs: repair capture token gate and contract snapshot | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 20:46:06 EST |
| bob-cli | [`4fe01f6`](https://github.com/bobs-org/bob-cli/commit/4fe01f61a0736de5a1472926f0ccd44fd897ef9f) | docs(capture): index relation label spelling for search | [bob-cli-s8.6](bob-cli-s8.6.md) | 2026-11-30 21:20:30 EST |
| bob-cli | [`eee521e`](https://github.com/bobs-org/bob-cli/commit/eee521e100369dd52541ef30a546b9b716b02736) | docs(periods): describe When chart rendering | [bob-cli-s8.8](bob-cli-s8.8.md) | 2026-11-30 23:05:11 EST |
| bob-plugins | [`bob-plugins@bacf5d5`](https://github.com/bobs-org/bob-plugins/commit/bacf5d527518ce756132347141b2c6467b243ad1) | feat(period-strip): add Gap Time When charts | [bob-cli-s8.8](bob-cli-s8.8.md) | 2026-11-30 23:06:17 EST |
| bob-cli | [`d3bb205`](https://github.com/bobs-org/bob-cli/commit/d3bb205cd60bf891b9bc3a62f78dd9efb10e84fb) | fix(completion): avoid cache writes during completion | [bob-cli-s8.8](bob-cli-s8.8.md) | 2026-12-01 02:12:11 EST |
| bob-plugins | [`bob-plugins@7e21b8d`](https://github.com/bobs-org/bob-plugins/commit/7e21b8dabb72d02ca86d3355f7e112945625caad) | test(fixtures): align dependent move expectations | [bob-cli-s8.8](bob-cli-s8.8.md) | 2026-12-01 02:18:59 EST |
| bob-cli | [`010db0c`](https://github.com/bobs-org/bob-cli/commit/010db0c797d9615428c95537cf3fa50104d51ceb) | docs(stats): document Gap Time span family in Obsidian Stats | [bob-cli-s8.9](bob-cli-s8.9.md) | 2026-12-01 03:29:40 EST |
| bob-plugins | [`bob-plugins@243c4f3`](https://github.com/bobs-org/bob-plugins/commit/243c4f3d95a4571d4449dc9639503d59fb1d7408) | feat(stats): add Gap Time coverage, gaps tiles, and span bars | [bob-cli-s8.9](bob-cli-s8.9.md) | 2026-12-01 03:30:47 EST |
| chezmoi | [`chezmoi@fa5f43a`](https://github.com/bbugyi200/dotfiles/commit/fa5f43afcbe733045af4e670e5f8b3994a108c41) | feat(bob): opt Stats overview into gaps and coverage tiles | [bob-cli-s8.9](bob-cli-s8.9.md) | 2026-12-01 03:31:55 EST |
| bob-cli | [`cf98214`](https://github.com/bobs-org/bob-cli/commit/cf98214778e235524e2a97bb9e59a316b4ab4dae) | feat(memory): add Gap Time glossary and decisions | [bob-cli-s8.12](bob-cli-s8.12.md) | 2026-12-01 03:41:48 EST |
| bob-cli | [`cae78ce`](https://github.com/bobs-org/bob-cli/commit/cae78ceebf144595de62005b2e81382d4f08fdc8) | docs: regenerate glossary and decisions for Gap Time memory | [bob-cli-s8](README.md) | 2026-12-01 04:08:00 EST |
| bob-cli--plans | [`bob-cli--plans@8b328e3`](https://github.com/bobs-org/bob-cli--plans/commit/8b328e3966483e5cbcb988a46467821908d3ef3a) | chore(plans): mark gap\_time epic plan done | [bob-cli-s8](README.md) | 2026-12-01 04:08:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sg.land][1] | Need causal owner of docs-check regression introduced by s8.6 commit 8f6d648e | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sg.land/README.md

<!-- sase:referenced-by:end -->
