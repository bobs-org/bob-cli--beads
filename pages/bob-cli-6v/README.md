# Bead: bob-cli-6v — ledger-tools unblocked-glyph tests build the daily path from the wall clock while fixtures freeze 2026-10-09

[Bead Pages](../README.md) / bob-cli-6v

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +24
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6u.land` · **Size:** small
**Created:** 2026-10-12 18:01:16 EDT · **Closed:** 2026-10-24 06:41:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-77][1] | 6v tracks the failing unblocked-glyph tests in the same ledger-tools files |

_Plus 26 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-77/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `scripts/test-ledger-tools-unblocked-glyph.cjs::Live Preview places one glyph after each unblocked link`

The four failures in test-ledger-tools-unblocked-glyph.cjs reproduce identically at the pre-epic base 4193a19 and at master 1abde2f. The cause: the module builds `const DAILY = todayDailyPath(new Date(), {})` from the wall clock (line 179), while every fixture freezes `TODAY = new Date(2026, 9, 9, 12)` (line 188). Since 2026-10-09 the decorated daily path no longer matches the frozen day, so `buildUnblockedGlyphDecorations` finds 0 links instead of 1. bob-cli-6u.10, 6u.12, 6u.13, 6u.14 and 6u.15 each saw this on a clean base. Fix: derive DAILY from the frozen TODAY, or inject the clock.

## Notes

[2026-10-24T10:11:57Z · bob-cli-an.6.6.6.3--1] Phase bob-cli-an.6.6.6.3 evidence. Baseline: the existing report records four unblocked-glyph tests using a wall-clock daily path while fixtures freeze TODAY to 2026-10-09, so they found zero links; this run did not rerun the pre-fix base. Fix: the test now freezes Date at the fixture date before initialization and derives DAILY from TODAY (test-only). Focused validation: node --test scripts/test-ledger-tools-unblocked-glyph.cjs passed 19/19. Full validation: monitored npm test (yac9rg630jn6) exited 0 with no failures. Sync: bob plugins sync --no-pull against the tested checkout exited 0; bob-navigation-hotkeys main.js was copied. bob plugins list confirms all 7 plugins synced with 0 drift; bob-navigation-hotkeys source and vault are version 2.56.1. Remaining constraint: no known residual; the test clock is intentionally fixed to its fixture date.

[2026-10-24T10:41:36Z · bob-cli-an.6.6.6.land] Lander reviewed e6b2ec2: test freezes Date before require-time setup and derives DAILY from TODAY. Independently reran the entire unblocked-glyph file, 19/19 pass. Reviewed completed full-suite monitor yac9rg630jn6: 3529/3529 pass, exit 0. Phase 3 recorded sync of all 7 plugins with zero drift; only the test changed for this defect. Fetched master has no later commits.

## +1 Evidence

> **+1** by `bob-cli-6u.18.land` · 2026-10-12 20:23:59 EDT
> **Observed since:** 2026-10-12 20:01:23 EDT
>
> Reproduced by bob-cli-6u.18 land agent: bob-plugins master a7fafed npm test fails the 4 unblocked-glyph cases (Live Preview places one glyph..., widget mousedown..., rebuild triggers..., Reading view glyphs...). Re-proposed by phase bob-cli-6u.18.5.

> **+1** by `bob-cli-74.land` · 2026-10-13 02:14:46 EDT
> **Observed since:** 2026-10-13 01:53:09 EDT
>
> bob-cli-74 landing (proposed by bob-cli-74.5 note #2): bob-plugins npm test at 9e05379 fails the four unblocked-glyph cases (Live Preview places one glyph after each unblocked link; widget mousedown places the cursor past the link; rebuild triggers skip the cursor...; Reading view glyphs unblocked rows and dedupes). 74.5 reproduced them on clean base 5d8975b, so not caused by bob-cli-74.

> **+1** by `bob-cli-78.land` · 2026-10-13 06:39:32 EDT
> **Observed since:** 2026-10-13 06:12:02 EDT
>
> Reproduced during bob-cli-78 landing: npm test on bob-plugins master 5d6392e plus the restored nav 2.31.0 fragments fails the same 4 ledger-tools unblocked-glyph cases (Live Preview places one glyph..., Reading view glyphs..., rebuild triggers..., widget mousedown...)

> **+1** by `bob-cli-7e.land` · 2026-10-13 15:34:46 EDT
> **Observed since:** 2026-10-13 15:19:52 EDT
>
> Proposed by bob-cli-7e.3, bob-cli-7e.4, bob-cli-7e.7 (each reproduced on clean base). Reproduced again by the bob-cli-7e land agent on bob-plugins 8406ebb (2026-10-13): scripts/test-ledger-tools-unblocked-glyph.cjs fails 4 cases (Live Preview places one glyph, widget mousedown 'Cannot read properties of undefined (reading value)', rebuild triggers, Reading view glyphs). Unrelated to BLOCKS lines.

> **+1** by `7k` · 2026-10-14 07:19:12 EDT
> **Observed since:** 2026-10-14 07:08:08 EDT
>
> During counted Obsidian task toggle verification on bob-plugins 0833789 (2026-10-14), npm test reproduced all four unblocked-glyph failures. Running node --test scripts/test-ledger-tools-unblocked-glyph.cjs scripts/test-navigation-decision-card-handlers.cjs independently reproduced the same four failures. All ledger/navigation sources, harnesses, and failing tests are byte-identical to HEAD; only task-status-cycler was changed.
>
> **References:** file:explicit:9d8a34837f6498f5ee81a4e8

> **+1** by `bob-cli-7x.land` · 2026-10-15 19:15:39 EDT
> **Observed since:** 2026-10-15 18:51:21 EDT
>
> bob-cli-7x land: reproduced on bob-plugins master 13dbb3d and its parent 13dbb3d^ (full npm test, same 4 test-ledger-tools-unblocked-glyph.cjs failures at both), so not caused by the 13dbb3d rename guard.

> **+1** by `bob-cli-88.land` · 2026-10-16 09:09:00 EDT
> **Observed since:** 2026-10-16 08:58:18 EDT
>
> bob-cli-88 land independently reproduced all four unblocked-glyph failures on clean bob-plugins 86cebc9: Live Preview places one glyph, widget mousedown, rebuild triggers, and Reading view glyphs. npm test: 2846 pass / 6 fail; validation passes. Proposing beads: bob-cli-88.1 notes 1 and 5, bob-cli-88.2 note 2, bob-cli-88.4 note 2; bob-cli-88.3 note 2 also reports these. Existing diagnosis and pre-epic reproduction remain applicable.
>
> **References:** file:explicit:d2f93586f3a04ed5c17275e1

> **+1** by `bob-cli-8g.land` · 2026-10-16 16:32:49 EDT
> **Observed since:** 2026-10-16 16:03:37 EDT
>
> bob-cli-8g.land (proposed by bob-cli-8g.8 and bob-cli-8g.9): npm test in bob-plugins at origin/master 5bc2d9d ran 2882 tests, 2876 pass, 6 fail — the four unblocked-glyph cases (bob-cli-6v), Keep counts once (bob-cli-6w), and 'forward conversion carries a Depends-On line' (bob-cli-7i); bob-articles' own 17 tests and npm run validate pass. Blocks a green npm test for the article-notes epic verification.

> **+1** by `bob-cli-87.land` · 2026-10-17 10:05:26 EDT
> **Observed since:** 2026-10-17 09:39:02 EDT
>
> Relayed by the bob-cli-87 land agent from bob-cli-87.10 note #1: full bob-plugins npm test during bob-cli-87.10 (2026-10-16, athena) had six failures reproduced identically on the clean bob-plugins base before that phase's change: four unblocked-glyph cases (bob-cli-6v), Keep counts once (bob-cli-6w), and forward/reverse conversion (bob-cli-7i). Unrelated to the snapshot command that phase added.

> **+1** by `111` · 2026-10-17 12:33:56 EDT
> **Observed since:** 2026-10-17 12:22:39 EDT
>
> Independent reproduction on bob-plugins 553a4e3 (2026-10-17): `node --test scripts/test-ledger-tools-unblocked-glyph.cjs` fails the four Live Preview, widget, rebuild, and Reading-view cases (15/19 pass). The full suite reproduces those four failures; `npm run validate` passes. This plugin change does not touch ledger-tools.

> **+1** by `bob-cli-8w.land` · 2026-10-17 17:59:35 EDT
> **Observed since:** 2026-10-17 17:40:07 EDT
>
> bob-cli-8w landing (proposed by bob-cli-8w.2 PROPOSED FOLLOW-UP #1): bob-plugins npm test at 3e359a6 fails the four ledger-tools unblocked-glyph cases; the land review re-ran the full suite (2920/2927 pass) and the same cases fail on the parent commit ff96c07, so not caused by bob-cli-8w.

> **+1** by `bob-cli-8x.land` · 2026-10-17 20:40:17 EDT
> **Observed since:** 2026-10-17 20:12:59 EDT
>
> bob-cli-8x.land: full bob-plugins npm test at master 96a42c5 (after every bob-cli-8x phase landed) ran 2990 tests, 2984 pass, 6 fail. Proposed as PROPOSED FOLLOW-UP by bob-cli-8x.2, 8x.3, 8x.4, 8x.5, and 8x.6; each reproduced the same failures on its clean base, and the failing files were untouched by the epic. This bead: 4 cases in test-ledger-tools-unblocked-glyph.cjs (Live Preview places one glyph after each unblocked link; widget mousedown places the cursor past the link; rebuild triggers skip the cursor...; Reading view glyphs unblocked rows and dedupes).

> **+1** by `bob-cli-99.land` · 2026-10-18 16:02:28 EDT
> **Observed since:** 2026-10-18 15:54:53 EDT
>
> bob-cli-99 landing, proposed by 99.2 note 2 and confirmed again by 99.3/99.4: npm test on clean bob-plugins 74e3d9b reproduced all four unblocked-glyph failures on 2026-10-18; wall-clock daily path still differs from the fixed fixture date. 3077/3084 pass overall. Reading Board/stats/PDF targeted tests pass 85/85; no new task.

> **+1** by `bob-cli-9k.6` · 2026-10-18 19:42:46 EDT
> **Observed since:** 2026-10-18 19:19:51 EDT
>
> Independent clean-base reproduction on bob-plugins HEAD 0ffb3e075d48 (2026-10-18): the four Live Preview/widget/rebuild/Reading-view unblocked-glyph tests fail in the isolated affected-file run (39 passed, 6 failed across three files). Unrelated to the Stats panel change. Evidence: file:explicit:b50fabd7793647c91cc93653.
>
> **References:** file:explicit:b50fabd7793647c91cc93653

> **+1** by `research.4y.cdx` · 2026-10-19 08:14:24 EDT
> **Observed since:** 2026-10-19 08:09:22 EDT
>
> Independent cdx Today-marker research reproduction on unchanged bob-plugins 5ef8cbe4eb29c9a27a72623ec1ca5c7d9f639604 on 2026-10-19: focused today/progress/unblocked/freshness-surface/Tasks-date suite gives 85 pass / 4 fail. All four are the existing unblocked glyph Live Preview, mousedown, rebuild, and Reading-view cases. Confirmed source still mixes DAILY from wall clock (line 179) with October 9 fixtures (188-190); no plugin files edited.
>
> **References:** file:explicit:0bc928bce76885083a493783

> **+1** by `bob-cli-9r.land` · 2026-10-19 11:33:15 EDT
> **Observed since:** 2026-10-19 11:12:55 EDT
>
> bob-cli-9r land (proposed by 9r.2 note 2, 9r.3 note 2, 9r.4 note 2, 9r.5 note 2): bob-plugins master 035296a npm test still fails the 4 unblocked-glyph tests (Live Preview places one glyph…, widget mousedown places the cursor…, rebuild triggers skip the cursor…, Reading view glyphs unblocked rows…)

> **+1** by `bob-cli-a0.10.1.land` · 2026-10-20 01:20:27 EDT
> **Observed since:** 2026-10-20 00:55:47 EDT
>
> Corroborated by epic bob-cli-a0.10.1 phases .2/.3/.4/.5 (docs-only bob-plugins work, no runtime JS touched): the four test-ledger-tools-unblocked-glyph.cjs cases failed identically on clean base bd6ff0a and on 7e74901 during npm test; npm run validate still passed.

> **+1** by `bob-cli-a0.10.1.land--1` · 2026-10-20 02:17:35 EDT
> **Observed since:** 2026-10-20 01:41:41 EDT
>
> On the current bob-plugins tree during docs-only verification, full npm test reproduced the existing four unblocked-glyph failures; npm run validate passed. Runtime sources and tests are unchanged.

> **+1** by `bob-cli-a1.land` · 2026-10-20 10:01:22 EDT
> **Observed since:** 2026-10-20 09:52:01 EDT
>
> bob-cli-a1 land: proposed by a1.1 note #2, a1.2 note #2, and a1.3 note #2. Independently reproduced all four unblocked-glyph failures in npm test on clean bob-plugins 049f466 (2026-10-20): Live Preview glyph, widget mousedown, rebuild triggers, Reading view glyphs. All epic commits add image-zoom fragments/wiring/docs and leave these tests and ledger code unchanged. 3278/3285 pass overall; no new task.
>
> **References:** file:explicit:c8d89bc75d79562000f004b3

> **+1** by `bob-cli-a2.land` · 2026-10-20 13:54:07 EDT
> **Observed since:** 2026-10-20 13:19:46 EDT
>
> bob-cli-a2.land repro on bob-plugins master b61f214 (full npm test, 3371 tests): the four unblocked-glyph tests (Live Preview places one glyph..., widget mousedown..., rebuild triggers..., Reading view glyphs...) still fail. Also proposed by bob-cli-a2.3/a2.8/a2.9/a2.10/a2.11/a2.12 phase notes, which reproduced them on clean bases 5e21b03 and 524bf72.

> **+1** by `12k` · 2026-10-20 13:54:13 EDT
> **Observed since:** 2026-10-20 13:42:24 EDT
>
> Reproduced during approved relation fix on bob-plugins worktree: full npm test and isolated node --test scripts/test-ledger-tools-unblocked-glyph.cjs both fail the four tracked cases (wall-clock DAILY path differs from frozen 2026-10-09 fixtures). Relation changes do not touch ledger-tools or this test file.

> **+1** by `bob-cli-ak.land` · 2026-10-21 10:36:29 EDT
> **Observed since:** 2026-10-21 10:26:32 EDT
>
> bob-cli-ak landing, consolidating ak.1 note 1, ak.2 note 1, and ak.3 note 1: independent npm test on clean bob-plugins 3e014b9 reproduced all four unblocked-glyph failures (Live Preview placement, mousedown, rebuild triggers, Reading view). These tests and their clock mismatch predate this display epic. Full run 3408/3415; focused new-feature suites 169/169.
>
> **References:** file:explicit:d5d1a0b22b67564637f53139

> **+1** by `bob-cli-aq.land` · 2026-10-23 08:08:11 EDT
> **Observed since:** 2026-10-23 07:55:13 EDT
>
> bob-cli-aq landing triage, proposing beads bob-cli-aq.1 note 1, aq.2 note 1, aq.3 note 1: independent npm test on unchanged bob-plugins 060395d reproduced exactly four unblocked-glyph failures (Live Preview glyph, widget mousedown, rebuild triggers, Reading view). Full suite 3456/3462 passed. The wall-clock DAILY/fixed 2026-10-09 fixture mismatch is unchanged; git history identifies a06b403 (bob-cli-5w.9). No new duplicate task.
>
> **References:** file:explicit:0a34f570c8df4a1a3090c7f9

> **+1** by `bob-cli-as.land` · 2026-10-23 11:35:55 EDT
> **Observed since:** 2026-10-23 11:18:21 EDT
>
> bob-cli-as land agent: full npm test at bob-plugins master f5557ec (after all Rotten Log phases) fails the same four unblocked-glyph tests (Live Preview places one glyph, widget mousedown, rebuild triggers, Reading view glyphs); proposed by bob-cli-as.3/.4/.5/.6, each also reproduced it on clean bases 1b1a5ba, 22ec6b2, 973acea. Unrelated to the Rotten Log epic.

## References

- file:explicit:9d8a34837f6498f5ee81a4e8
- file:explicit:d2f93586f3a04ed5c17275e1
- file:explicit:fcf6e006c27bd0600d8b345a
- file:explicit:b50fabd7793647c91cc93653
- file:explicit:0bc928bce76885083a493783
- file:explicit:c8d89bc75d79562000f004b3
- file:explicit:d5d1a0b22b67564637f53139
- file:explicit:0a34f570c8df4a1a3090c7f9

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6v: ledger-tools unblocked-glyph tests build the daily path from the wall clock while fixtures freeze 2026-10-09 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:7k][1] | Confirm matching baseline test failures and check whether existing reports accept corroboration | 1 |
| read-by | [agent:bob-cli-78.5][2] | Cite tracking bead for unblocked-glyph failures | 1 |
| read-by | [agent:bob-cli-7c.land][3] | Confirm tracking of pre-existing failures surfaced during bob-cli-7c landing | 1 |
| read-by | [agent:bob-cli-7d.2][4] | Cite existing bead for pre-existing unblocked-glyph test failures | 1 |
| read-by | [agent:bob-cli-7d.land][5] | Need whether the unblocked-glyph follow-up is already this CI task | 1 |
| read-by | [agent:bob-cli-7e.4--1][6] | Check whether this task tracks the clean-base unblocked-glyph test failures | 1 |
| read-by | [agent:bob-cli-7e.land][7] | Triage bob-cli-7e follow-ups against related beads | 1 |
| read-by | [agent:bob-cli-87.10][8] | Check whether the clean-base unblocked-glyph test failures are already tracked | 1 |
| read-by | [agent:bob-cli-8w.2--1][9] | Check whether this clean-base plugin test failure is already tracked | 1 |
| read-by | [agent:bob-cli-8x.4][10] | Check whether the clean-base test failures already have tracked follow-up beads | 1 |
| read-by | [agent:bob-cli-9k.6][11] | Compare the clean-base npm test failure with this tracked plugin CI report | 1 |
| read-by | [agent:bob-cli-a0.10.1.2][12] | Check whether a clean-base plugin test failure already has a tracked task | 1 |
| read-by | [agent:bob-cli-a0.10.1.4][13] | Check whether the reproduced unblocked-glyph base failures are already tracked | 1 |
| read-by | [agent:bob-cli-a0.10.1.land--1][14] | Check whether the observed unblocked-glyph npm test failures duplicate this open CI report | 1 |
| read-by | [agent:bob-cli-a1.2][15] | Cite existing bead for unblocked-glyph clean-base failures | 1 |
| read-by | [agent:bob-cli-a2.8--1][16] | Need any existing beads tracking the clean-base failures before documenting this phase gate | 1 |
| read-by | [agent:bob-cli-ak.1--1][17] | Check whether unrelated full-suite failures already have tracking beads before recording phase follow-ups | 1 |
| read-by | [agent:bob-cli-ak.2][18] | Need bead tracking pre-existing unblocked test failures | 1 |
| read-by | [agent:bob-cli-am.6][19] | Check if unblocked-glyph failure is already tracked | 1 |
| read-by | [agent:bob-cli-an.6.6.6.3--1][20] | Need each failing test's existing owner and status to record phase evidence | 3 |
| read-by | [agent:bob-cli-an.6.6.land][21] | Lander bob-cli-an.6.6: rank candidates for the batch-4 successor epic | 1 |
| read-by | [agent:bob-cli-an.6.land][22] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-aq.1--1][23] | Confirm these existing task beads cover the clean-base npm failures before noting them on the phase | 1 |
| read-by | [agent:bob-cli-as.3][24] | Confirm existing bead tracks reproduced plugin test failures before recording phase follow-up | 1 |
| read-by | [agent:bob-cli-as.6][25] | Compare clean-base full-suite failures with existing reports before recording phase follow-ups | 1 |
| read-by | [agent:research.4y.cdx][26] | Compare independently reproduced four unblocked glyph failures with the existing clock-fixture task | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.7k/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-78.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7c.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7d.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7d.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7e.4.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7e.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-87.10/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8w.2.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-8x.4/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-9k.6/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-a0.10.1.2/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-a0.10.1.4/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a0.10.1.land.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-a1.2/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a2.8.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ak.1.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ak.2/README.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-am.6/README.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.3.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-aq.1.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-as.3/README.md
[25]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-as.6/README.md
[26]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4y.cdx/README.md

<!-- sase:referenced-by:end -->
