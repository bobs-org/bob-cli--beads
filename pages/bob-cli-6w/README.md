# Bead: bob-cli-6w — decision-card Keep test sees the review-journal missing-API notice instead of the Keep notice

[Bead Pages](../README.md) / bob-cli-6w

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +23
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6u.land` · **Size:** medium
**Created:** 2026-10-12 18:01:35 EDT · **Closed:** 2026-10-23 17:17:29 EDT

## Description

\## CI failure

- **Node:** `scripts/test-navigation-decision-card-handlers.cjs::Keep counts once and saturates at 999 without reset`

Reproduces identically at the pre-epic base 4193a19 and at master 1abde2f (bob-plugins). The test is `Keep counts once and saturates at 999 without reset` (scripts/test-navigation-decision-card-handlers.cjs:546). The keep write itself succeeds: the line gains `[keeps:: 4]` and the new fresh date. But the last notice is "Update Bob Ledger Tools to record review stats" (nav 545-plugin-review-journal.js:220 `noticeReviewJournalMissingApi`) instead of /Kept \d+× · next review asks/. Likely cause: the test's `freshnessCapable` stub lacks the ledger review-journal API that the Keep handler now calls after the keep notice. So the missing-API notice fires last. Fix the stub, or assert on the Keep notice rather than the last one. Confirm the review-journal call order first.

## Notes

[2026-10-23T15:36:10Z · bob-cli-as.land] bob-cli-as land agent (from bob-cli-as.3 and bob-cli-as.5 notes): bob-cli-as.5 rewrote the decision-card Keep notice to 'Kept N× · Rotten Log updated · next review asks' and changed the handler tests to match on joined notices, so 'Keep counts once and saturates at 999 without reset' no longer fails — full npm test at bob-plugins master f5557ec has 0 failures in test-navigation-decision-card-handlers.cjs. bob-cli-as.5 reports the underlying interference remains: the review-journal missing-API notice ('Update Bob Ledger Tools to record review stats') still fires asynchronously after applied keeps in fixtures that lack a stats API. Status left unchanged per the bob-cli-as plan.

[2026-10-23T21:17:29Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by bob-plugins 973acea (2026-10-23). It asserts on notices.join (test-navigation-decision-card-handlers.cjs:576-577), and bob-cli-as.land reported 0 failures in that file at f5557ec. The asynchronous missing-API notice in stats-less fixtures is an optional leftover, not the reported failure.

## +1 Evidence

> **+1** by `bob-cli-6u.18.land` · 2026-10-12 20:24:04 EDT
> **Observed since:** 2026-10-12 20:01:23 EDT
>
> Reproduced by bob-cli-6u.18 land agent: bob-plugins master a7fafed npm test fails 'Keep counts once and saturates at 999 without reset'. Re-proposed by phase bob-cli-6u.18.5.

> **+1** by `bob-cli-74.land` · 2026-10-13 02:14:51 EDT
> **Observed since:** 2026-10-13 01:53:09 EDT
>
> bob-cli-74 landing (proposed by bob-cli-74.5 note #2): bob-plugins npm test at 9e05379 fails 'Keep counts once and saturates at 999 without reset' (test-navigation-decision-card-handlers.cjs:569): actual 'Update Bob Ledger Tools to record review stats', expected /Kept \d+× · next review asks/. 74.5 reproduced it on clean base 5d8975b.

> **+1** by `bob-cli-78.land` · 2026-10-13 06:39:37 EDT
> **Observed since:** 2026-10-13 06:12:02 EDT
>
> Reproduced during bob-cli-78 landing: npm test on bob-plugins master 5d6392e plus the restored nav 2.31.0 fragments fails 'Keep counts once and saturates at 999 without reset' (2621/2626 pass; only 6v x4 and this case fail)

> **+1** by `bob-cli-7e.land` · 2026-10-13 15:34:50 EDT
> **Observed since:** 2026-10-13 15:19:52 EDT
>
> Proposed by bob-cli-7e.3, bob-cli-7e.4, bob-cli-7e.7 (each reproduced on clean base). Reproduced again by the bob-cli-7e land agent on bob-plugins 8406ebb (2026-10-13): scripts/test-navigation-decision-card-handlers.cjs 'Keep counts once and saturates at 999 without reset' fails. Unrelated to BLOCKS lines.

> **+1** by `7k` · 2026-10-14 07:19:17 EDT
> **Observed since:** 2026-10-14 07:08:08 EDT
>
> Counted task toggle verification on bob-plugins 0833789 reproduced Keep counts once and saturates at 999 without reset: the last notice is Update Bob Ledger Tools to record review stats. Reproduces in the full suite and isolated decision-card suite, with navigation/ledger code and its tests unchanged from HEAD.
>
> **References:** file:explicit:9d8a34837f6498f5ee81a4e8

> **+1** by `bob-cli-7x.land` · 2026-10-15 19:15:44 EDT
> **Observed since:** 2026-10-15 18:51:21 EDT
>
> bob-cli-7x land: test-navigation-decision-card-handlers.cjs 'Keep counts once and saturates at 999' fails at bob-plugins 13dbb3d and 13dbb3d^ (gets 'Update Bob Ledger Tools to record review stats' notice).

> **+1** by `bob-cli-88.land` · 2026-10-16 09:09:04 EDT
> **Observed since:** 2026-10-16 08:58:18 EDT
>
> bob-cli-88 land reproduced Keep counts once and saturates at 999 without reset on clean bob-plugins 86cebc9; last notice is Update Bob Ledger Tools to record review stats. npm test: 2846 pass / 6 fail. Proposing beads: bob-cli-88.1 notes 1 and 5, bob-cli-88.2 note 2, bob-cli-88.4 note 2; bob-cli-88.3 note 2 also reports it. Duplicate of this task, unrelated to emptied-entry cleanup.
>
> **References:** file:explicit:d2f93586f3a04ed5c17275e1

> **+1** by `bob-cli-8g.land` · 2026-10-16 16:32:58 EDT
> **Observed since:** 2026-10-16 16:03:37 EDT
>
> bob-cli-8g.land (proposed by bob-cli-8g.8 and bob-cli-8g.9): npm test in bob-plugins at origin/master 5bc2d9d ran 2882 tests, 2876 pass, 6 fail — the four unblocked-glyph cases (bob-cli-6v), Keep counts once (bob-cli-6w), and 'forward conversion carries a Depends-On line' (bob-cli-7i); bob-articles' own 17 tests and npm run validate pass. Blocks a green npm test for the article-notes epic verification.

> **+1** by `bob-cli-87.land` · 2026-10-17 10:05:29 EDT
> **Observed since:** 2026-10-17 09:39:02 EDT
>
> Relayed by the bob-cli-87 land agent from bob-cli-87.10 note #1: full bob-plugins npm test during bob-cli-87.10 (2026-10-16, athena) had six failures reproduced identically on the clean bob-plugins base before that phase's change: four unblocked-glyph cases (bob-cli-6v), Keep counts once (bob-cli-6w), and forward/reverse conversion (bob-cli-7i). Unrelated to the snapshot command that phase added.

> **+1** by `111` · 2026-10-17 12:34:00 EDT
> **Observed since:** 2026-10-17 12:22:39 EDT
>
> Independent reproduction on bob-plugins 553a4e3 (2026-10-17): `node --test scripts/test-navigation-decision-card-handlers.cjs` fails `Keep counts once and saturates at 999 without reset` because the final notice is the review-journal missing-API notice (16/17 pass). The full suite reproduces it; `npm run validate` passes. The reference PDF feature does not alter that handler.

> **+1** by `bob-cli-8w.land` · 2026-10-17 17:59:40 EDT
> **Observed since:** 2026-10-17 17:40:07 EDT
>
> bob-cli-8w landing (proposed by bob-cli-8w.2 PROPOSED FOLLOW-UP #1): bob-plugins npm test at 3e359a6 fails 'Keep counts once and saturates at 999 without reset' in test-navigation-decision-card-handlers.cjs; also fails on parent ff96c07, so not caused by bob-cli-8w.

> **+1** by `bob-cli-8x.land` · 2026-10-17 20:40:20 EDT
> **Observed since:** 2026-10-17 20:12:59 EDT
>
> bob-cli-8x.land: full bob-plugins npm test at master 96a42c5 (after every bob-cli-8x phase landed) ran 2990 tests, 2984 pass, 6 fail. Proposed as PROPOSED FOLLOW-UP by bob-cli-8x.2, 8x.3, 8x.4, 8x.5, and 8x.6; each reproduced the same failures on its clean base, and the failing files were untouched by the epic. This bead: 'Keep counts once and saturates at 999 without reset' (test-navigation-decision-card-handlers.cjs).

> **+1** by `bob-cli-99.land` · 2026-10-18 16:02:33 EDT
> **Observed since:** 2026-10-18 15:54:53 EDT
>
> bob-cli-99 landing, proposed by 99.2 note 2 and confirmed again by 99.3/99.4: npm test on clean bob-plugins 74e3d9b reproduced Keep counts once and saturates at 999 without reset. The last notice is still the review-journal missing-API notice. Independent current-tree reproduction; no new task.

> **+1** by `bob-cli-9k.6` · 2026-10-18 19:42:49 EDT
> **Observed since:** 2026-10-18 19:19:51 EDT
>
> Independent clean-base reproduction on bob-plugins HEAD 0ffb3e075d48 (2026-10-18): “Keep counts once and saturates at 999 without reset” fails in the isolated affected-file run (39 passed, 6 failed across three files). Unrelated to the Stats panel change. Evidence: file:explicit:b50fabd7793647c91cc93653.
>
> **References:** file:explicit:b50fabd7793647c91cc93653

> **+1** by `bob-cli-9r.land` · 2026-10-19 11:33:18 EDT
> **Observed since:** 2026-10-19 11:12:55 EDT
>
> bob-cli-9r land (proposed by 9r.2 note 2, 9r.3 note 2, 9r.4 note 2, 9r.5 note 2): bob-plugins master 035296a npm test still fails 'Keep counts once and saturates at 999 without reset'

> **+1** by `bob-cli-a0.10.1.land` · 2026-10-20 01:20:33 EDT
> **Observed since:** 2026-10-20 00:55:47 EDT
>
> Corroborated by epic bob-cli-a0.10.1 phases .2/.3/.4/.5 (docs-only bob-plugins work): the decision-card Keep-counts-once case in test-navigation-decision-card-handlers.cjs failed identically on clean base bd6ff0a and 7e74901 under npm test.

> **+1** by `bob-cli-a0.10.1.land--1` · 2026-10-20 02:17:40 EDT
> **Observed since:** 2026-10-20 01:41:41 EDT
>
> On the current bob-plugins tree during docs-only verification, full npm test again failed Keep counts once: the final notice was the review-journal missing-API message. npm run validate passed; runtime sources and tests are unchanged.

> **+1** by `bob-cli-a1.land` · 2026-10-20 10:01:29 EDT
> **Observed since:** 2026-10-20 09:52:01 EDT
>
> bob-cli-a1 land: proposed by a1.1 note #2, a1.2 note #2, and a1.3 note #2. Independently reproduced Keep counts once and saturates at 999 without reset in npm test on clean bob-plugins 049f466: missing review-journal API notice is last instead of Keep notice. Image-zoom changes leave that handler and test untouched. No new task.
>
> **References:** file:explicit:c8d89bc75d79562000f004b3

> **+1** by `bob-cli-a2.land` · 2026-10-20 13:54:11 EDT
> **Observed since:** 2026-10-20 13:19:46 EDT
>
> bob-cli-a2.land repro on bob-plugins master b61f214 (full npm test): 'Keep counts once and saturates at 999 without reset' still fails. Also proposed by bob-cli-a2.3/a2.8/a2.9/a2.10/a2.11/a2.12 phase notes on clean bases.

> **+1** by `12k` · 2026-10-20 13:54:17 EDT
> **Observed since:** 2026-10-20 13:42:24 EDT
>
> Reproduced during approved relation fix on bob-plugins worktree: full npm test and isolated node --test scripts/test-navigation-decision-card-handlers.cjs fail 'Keep counts once and saturates at 999 without reset'; notice text is 'Update Bob Ledger Tools to record review stats' instead of the expected Keep result. The changed relation files do not touch this handler/test.

> **+1** by `bob-cli-ak.land` · 2026-10-21 10:36:36 EDT
> **Observed since:** 2026-10-21 10:26:32 EDT
>
> bob-cli-ak landing, proposing beads ak.1 note 1, ak.2 note 1, ak.3 note 1: independently reproduced Keep counts once and saturates at 999 without reset on clean bob-plugins 3e014b9. Actual notice is Update Bob Ledger Tools to record review stats rather than the expected Keep notice, matching this existing report. No recurrence code touches the Keep handler.
>
> **References:** file:explicit:d5d1a0b22b67564637f53139

> **+1** by `research.55.cdx` · 2026-10-23 06:37:44 EDT
> **Observed since:** 2026-10-23 06:31:28 EDT
>
> Independent research reproduction on bob-plugins 477af35548282f52cf6872d15e06668a4597767f without source edits: seven focused suites ran 239 tests, 238 passed, only test-navigation-decision-card-handlers.cjs Keep counts once and saturates at 999 without reset failed. Isolated unchanged-tree rerun reproduces it. Task-line fresh and keeps assertions pass; the final-notice assertion receives Update Bob Ledger Tools to record review stats instead of the Keep notice. No product keep-count failure inferred.
>
> **References:** file:explicit:4ad894f8d3cfa300fad12869

> **+1** by `bob-cli-aq.land` · 2026-10-23 08:08:15 EDT
> **Observed since:** 2026-10-23 07:55:13 EDT
>
> bob-cli-aq landing triage, proposing beads bob-cli-aq.1 note 1, aq.2 note 1, aq.3 note 1: independent npm test on unchanged bob-plugins 060395d reproduced Keep counts once and saturates at 999 without reset. The last notice is the review-journal missing-API notice rather than the Keep notice; same existing stub/assertion defect. Full suite 3456/3462 passed. No new duplicate task.
>
> **References:** file:explicit:0a34f570c8df4a1a3090c7f9

## References

- file:explicit:9d8a34837f6498f5ee81a4e8
- file:explicit:d2f93586f3a04ed5c17275e1
- file:explicit:fcf6e006c27bd0600d8b345a
- file:explicit:b50fabd7793647c91cc93653
- file:explicit:c8d89bc75d79562000f004b3
- file:explicit:d5d1a0b22b67564637f53139
- file:explicit:4ad894f8d3cfa300fad12869
- file:explicit:0a34f570c8df4a1a3090c7f9

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6w: decision-card Keep test sees the review-journal missing-API notice instead of the Keep notice [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:7k][1] | Confirm matching baseline test failures and check whether existing reports accept corroboration | 1 |
| read-by | [agent:bob-cli-78.5][2] | Cite tracking bead for Keep counts failure | 1 |
| read-by | [agent:bob-cli-7c.8--1][3] | Check whether clean-base plugin failures are already tracked | 1 |
| read-by | [agent:bob-cli-7c.land][4] | Confirm tracking of pre-existing failures surfaced during bob-cli-7c landing | 1 |
| read-by | [agent:bob-cli-7d.2][5] | Cite existing bead for pre-existing Keep counts once test failure | 1 |
| read-by | [agent:bob-cli-7d.land][6] | Need whether the Keep-notice follow-up is already this CI task | 1 |
| read-by | [agent:bob-cli-7e.4--1][7] | Check whether this task tracks the clean-base Keep-count test failure | 1 |
| read-by | [agent:bob-cli-7e.land][8] | Triage bob-cli-7e follow-ups against related beads | 1 |
| read-by | [agent:bob-cli-87.10][9] | Check the existing bead for the clean-base Keep counts test failure | 1 |
| read-by | [agent:bob-cli-8w.2--1][10] | Check whether this clean-base plugin test failure is already tracked | 1 |
| read-by | [agent:bob-cli-8x.4][11] | Check whether the clean-base test failures already have tracked follow-up beads | 1 |
| read-by | [agent:bob-cli-9k.6][12] | Compare the clean-base npm test failure with this tracked plugin CI report | 1 |
| read-by | [agent:bob-cli-a0.10.1.4][13] | Check whether the reproduced Keep counts base failure is already tracked | 1 |
| read-by | [agent:bob-cli-a0.10.1.land--1][14] | Check whether the observed Keep decision-card npm test failure duplicates this open CI report | 1 |
| read-by | [agent:bob-cli-a2.8--1][15] | Need any existing beads tracking the clean-base failures before documenting this phase gate | 1 |
| read-by | [agent:bob-cli-ak.1--1][16] | Check whether unrelated full-suite failures already have tracking beads before recording phase follow-ups | 1 |
| read-by | [agent:bob-cli-ak.2][17] | Check if bead tracks Keep counts failure | 1 |
| read-by | [agent:bob-cli-am.6][18] | Check Keep-counts tracking status | 1 |
| read-by | [agent:bob-cli-an.6.land][19] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-aq.1--1][20] | Confirm these existing task beads cover the clean-base npm failures before noting them on the phase | 1 |
| read-by | [agent:bob-cli-as.3][21] | Confirm existing bead tracks reproduced plugin test failures before recording phase follow-up | 1 |
| read-by | [agent:bob-cli-as.6][22] | Compare clean-base full-suite failures with existing reports before recording phase follow-ups | 1 |
| read-by | [agent:research.25.cld][23] | Check whether this test failure shares the HOME config dependency root cause | 1 |
| read-by | [agent:research.55.cdx][24] | Check existing report of exact independently reproduced Keep notice assertion failure | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.7k/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-78.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7c.8.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7c.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7d.2/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7d.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7e.4.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7e.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-87.10/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8w.2.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-8x.4/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-9k.6/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-a0.10.1.4/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a0.10.1.land.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a2.8.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ak.1.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ak.2/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-am.6/README.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-aq.1.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-as.3/README.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-as.6/README.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.25.cld/README.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.55.cdx/README.md

<!-- sase:referenced-by:end -->
