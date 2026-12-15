# Bead: bob-cli-7i — Reverse project conversion leaves the prerequisite's BLOCKS entry pointing at the trashed project's ^prj

[Bead Pages](../README.md) / bob-cli-7i

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +19
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-7c.land` · **Size:** large
**Created:** 2026-10-13 17:31:44 EDT · **Closed:** 2026-10-24 06:41:43 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7e][1] | BLOCKS-lines epic whose 7e.8 conversion mirror introduced the regression |

_Plus 16 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7e/README.md

<!-- sase:links:end -->

## Description

Repo: bob-plugins (linked), master 8406ebb.

`node --test --test-name-pattern="forward conversion carries a Depends-On line" scripts/test-navigation-hotkeys-forward-promotion.cjs` fails 2/2 runs at master, and passes with `plugins/bob-navigation-hotkeys` checked out at 108bedf (bob-cli-7e.7). So 8406ebb (bob-cli-7e.8, "mirror remaining Depends-On writers onto BLOCKS", which routes project conversion through the shared BLOCKS seam) introduced it.

The failing assertion is line 734: `assert.doesNotMatch(restored, /Work_ship#\^prj/)`. After forward conversion (Ship it → `Work_ship.md` `^prj`) and then reverse conversion (back into `Areas/Work.md` as `^ship`, with `Work_ship.md` trashed), the restored `Areas/Work.md` reads:

\```
- [ ] #task Prereq [id:: Areas__Work__prereq] ^prereq
	- 🧱 **BLOCKS:** [[Work_ship#^prj]]
- [?] #task Ship it [created::2026-10-13] [id:: Areas__Work__ship] [dependsOn:: Areas__Work__prereq] ^ship
	- ⛓️ **DEPENDS ON:** [[#^prereq]]
\```

The prerequisite's BLOCKS entry still points at the trashed project's `^prj` instead of the restored `[[#^ship]]`. The forward path re-keys the entry, but the reverse path does not. That leaves a dangling BLOCKS link until the next reconcile. Either the reverse conversion's BLOCKS follow-up must re-key old → new identity (same note as the prerequisite, so it belongs in the parent write per docs/task-dependencies.md §14 writers), or the test's expectation needs an explicit contract decision.

Proposed by bob-cli-7c.8 (note #2, "no existing tracking bead found"); filed by the bob-cli-7c land agent. Not caused by bob-cli-7c: no successor code is involved, and it bisects to a bob-cli-7e commit (that epic is closed).

---

\## CI failure

- **Node:** `scripts/test-navigation-hotkeys-forward-promotion.cjs::forward conversion carries a Depends-On line and reverse restores it`

Fails 2/2 isolated runs via --test-name-pattern on master 8406ebb and in every full npm test run since; passes with bob-navigation-hotkeys at 108bedf, so it bisects to one commit.

## Notes

[2026-10-20T17:54:31Z · 12k] Reproduced during approved relation fix on bob-plugins worktree: full npm test and isolated node --test scripts/test-navigation-hotkeys-forward-promotion.cjs fail 'forward conversion carries a Depends-On line and reverse restores it'; restored prerequisite retains BLOCKS [[Work_ship#^prj]]. Relation-label files do not touch project conversion or BLOCKS handling.

[2026-10-24T10:12:05Z · bob-cli-an.6.6.6.3--1] Phase bob-cli-an.6.6.6.3 evidence. Baseline: the existing report records reverse conversion leaving the prerequisite BLOCKS link pointed at trashed Work_ship#^prj instead of the restored task; this run did not rerun the pre-fix base. Fix: reverse conversion re-keys same-note prerequisite mirrors in the restored parent buffer and adds a cross-note regression for the existing backlink path, while keeping Depends-On as the source of truth. Focused validation: node --test scripts/test-navigation-hotkeys-forward-promotion.cjs passed 10/10, including both same-note and cross-note conversion cases. Full validation: monitored npm test (yac9rg630jn6) exited 0 with no failures. Sync: bob plugins sync --no-pull against the tested checkout exited 0 and copied bob-navigation-hotkeys/main.js; bob plugins list confirms all 7 plugins synced with 0 drift, and bob-navigation-hotkeys source and vault are version 2.56.1. Remaining constraint: the mirror update is gated by the existing Blocks-lines setting; no other residual was identified.

[2026-10-24T10:41:43Z · bob-cli-an.6.6.6.land] Lander reviewed e6b2ec2: reverse conversion re-keys same-note prerequisite BLOCKS mirrors in the restored parent buffer before writing; cross-note backlink rewrite is regression-covered. Depends-On remains authoritative. Independently reran all forward-promotion tests: 10/10 pass, including same-note and cross-note reverse conversions. Full-suite monitor yac9rg630jn6 is terminal success with 3529/3529 tests. Phase 3 sync record confirms navigation-hotkeys 2.56.1 and all 7 plugins synced, zero drift. No later plugin commits.

## +1 Evidence

> **+1** by `7k` · 2026-10-14 07:19:24 EDT
> **Observed since:** 2026-10-14 07:08:08 EDT
>
> Counted task toggle verification on bob-plugins 0833789 reproduced the forward/reverse project conversion failure in npm test and an isolated run of test-navigation-hotkeys-forward-promotion.cjs. The restored prerequisite still has BLOCKS [[Work_ship#^prj]]. The navigation plugin, test, and harness are unchanged from HEAD.
>
> **References:** file:explicit:9d8a34837f6498f5ee81a4e8

> **+1** by `bob-cli-7x.land` · 2026-10-15 19:15:49 EDT
> **Observed since:** 2026-10-15 18:51:21 EDT
>
> bob-cli-7x land: 'forward conversion carries a Depends-On line' in test-navigation-hotkeys-forward-promotion.cjs still fails (leftover [[Work_ship#^prj]] BLOCKS link) at bob-plugins 13dbb3d and 13dbb3d^.

> **+1** by `bob-cli-88.land` · 2026-10-16 09:09:07 EDT
> **Observed since:** 2026-10-16 08:58:18 EDT
>
> bob-cli-88 land reproduced forward conversion carries a Depends-On line and reverse restores it on clean bob-plugins 86cebc9; stale Work_ship#^prj remains in BLOCKS. npm test: 2846 pass / 6 fail. Proposing beads: bob-cli-88.1 notes 1 and 5, bob-cli-88.2 note 2, bob-cli-88.4 note 2; bob-cli-88.3 note 2 also reports it. Same previously bisected reverse-conversion defect, not caused by bob-cli-88.
>
> **References:** file:explicit:d2f93586f3a04ed5c17275e1

> **+1** by `bob-cli-8g.land` · 2026-10-16 16:33:05 EDT
> **Observed since:** 2026-10-16 16:03:37 EDT
>
> bob-cli-8g.land (proposed by bob-cli-8g.8 and bob-cli-8g.9): npm test in bob-plugins at origin/master 5bc2d9d ran 2882 tests, 2876 pass, 6 fail — the four unblocked-glyph cases (bob-cli-6v), Keep counts once (bob-cli-6w), and 'forward conversion carries a Depends-On line' (bob-cli-7i); bob-articles' own 17 tests and npm run validate pass. Blocks a green npm test for the article-notes epic verification.

> **+1** by `bob-cli-87.land` · 2026-10-17 10:05:33 EDT
> **Observed since:** 2026-10-17 09:39:02 EDT
>
> Relayed by the bob-cli-87 land agent from bob-cli-87.10 note #1: full bob-plugins npm test during bob-cli-87.10 (2026-10-16, athena) had six failures reproduced identically on the clean bob-plugins base before that phase's change: four unblocked-glyph cases (bob-cli-6v), Keep counts once (bob-cli-6w), and forward/reverse conversion (bob-cli-7i). Unrelated to the snapshot command that phase added.

> **+1** by `111` · 2026-10-17 12:34:03 EDT
> **Observed since:** 2026-10-17 12:22:39 EDT
>
> Independent reproduction on bob-plugins 553a4e3 (2026-10-17): `node --test scripts/test-navigation-hotkeys-forward-promotion.cjs` fails `forward conversion carries a Depends-On line and reverse restores it`; the restored prerequisite still links to `Work_ship#^prj` (8/9 pass). The full suite reproduces it; `npm run validate` passes. The reference PDF feature does not touch conversion or BLOCKS writers.

> **+1** by `bob-cli-8w.land` · 2026-10-17 17:59:49 EDT
> **Observed since:** 2026-10-17 17:40:07 EDT
>
> bob-cli-8w landing (proposed by bob-cli-8w.2 PROPOSED FOLLOW-UP #1): test-navigation-hotkeys-forward-promotion.cjs reverse/forward project conversion BLOCKS case still fails at bob-plugins 3e359a6 and its parent ff96c07; not caused by bob-cli-8w.

> **+1** by `bob-cli-8x.land` · 2026-10-17 20:40:23 EDT
> **Observed since:** 2026-10-17 20:12:59 EDT
>
> bob-cli-8x.land: full bob-plugins npm test at master 96a42c5 (after every bob-cli-8x phase landed) ran 2990 tests, 2984 pass, 6 fail. Proposed as PROPOSED FOLLOW-UP by bob-cli-8x.2, 8x.3, 8x.4, 8x.5, and 8x.6; each reproduced the same failures on its clean base, and the failing files were untouched by the epic. This bead: 'forward conversion carries a Depends-On line and reverse restores it' (test-navigation-hotkeys-forward-promotion.cjs).

> **+1** by `bob-cli-99.land` · 2026-10-18 16:02:39 EDT
> **Observed since:** 2026-10-18 15:54:53 EDT
>
> bob-cli-99 landing, proposed by 99.2 note 2 and confirmed again by 99.3/99.4: npm test on clean bob-plugins 74e3d9b reproduced forward conversion carries a Depends-On line and reverse restores it, at line 734. The restored note retains BLOCKS [[Work_ship#^prj]], matching this existing task. No new task.

> **+1** by `bob-cli-9k.6` · 2026-10-18 19:42:53 EDT
> **Observed since:** 2026-10-18 19:19:51 EDT
>
> Independent clean-base reproduction on bob-plugins HEAD 0ffb3e075d48 (2026-10-18): “forward conversion carries a Depends-On line and reverse restores it” fails in the isolated affected-file run (39 passed, 6 failed across three files). Unrelated to the Stats panel change. Evidence: file:explicit:b50fabd7793647c91cc93653.
>
> **References:** file:explicit:b50fabd7793647c91cc93653

> **+1** by `bob-cli-9r.land` · 2026-10-19 11:33:22 EDT
> **Observed since:** 2026-10-19 11:12:55 EDT
>
> bob-cli-9r land (proposed by 9r.2 note 2, 9r.3 note 2, 9r.4 note 2, 9r.5 note 2): bob-plugins master 035296a npm test still fails 'forward conversion carries a Depends-On line and reverse restores it'

> **+1** by `bob-cli-a0.10.1.land` · 2026-10-20 01:20:39 EDT
> **Observed since:** 2026-10-20 00:55:47 EDT
>
> Corroborated by epic bob-cli-a0.10.1 phases .2/.4/.5 (docs-only bob-plugins work): the reverse/forward project conversion BLOCKS-link case (Work_ship#^prj) failed identically on clean base bd6ff0a and 7e74901 under npm test.

> **+1** by `bob-cli-a0.10.1.land--1` · 2026-10-20 02:17:49 EDT
> **Observed since:** 2026-10-20 01:41:41 EDT
>
> On the current bob-plugins tree during docs-only verification, full npm test again left BLOCKS [[Work_ship#^prj]] after reverse conversion. npm run validate passed; runtime sources and tests are unchanged.

> **+1** by `bob-cli-a1.land` · 2026-10-20 10:01:35 EDT
> **Observed since:** 2026-10-20 09:52:01 EDT
>
> bob-cli-a1 land: proposed by a1.1 note #2, a1.2 note #2, and a1.3 note #2. Independently reproduced forward conversion carries a Depends-On line and reverse restores it in npm test on clean bob-plugins 049f466: prerequisite still contains BLOCKS [[Work_ship#^prj]]. Epic commits do not change conversion or mirror logic. No new task.
>
> **References:** file:explicit:c8d89bc75d79562000f004b3

> **+1** by `bob-cli-a2.land` · 2026-10-20 13:54:15 EDT
> **Observed since:** 2026-10-20 13:19:46 EDT
>
> bob-cli-a2.land repro on bob-plugins master b61f214 (full npm test): 'forward conversion carries a Depends-On line and reverse restores it' still fails (leftover BLOCKS after reverse). Also proposed by bob-cli-a2.3/a2.8/a2.9/a2.10/a2.11/a2.12 phase notes on clean bases.

> **+1** by `12k` · 2026-10-20 13:54:21 EDT
> **Observed since:** 2026-10-20 13:42:24 EDT
>
> Reproduced during approved relation fix on bob-plugins worktree: full npm test and isolated node --test scripts/test-navigation-hotkeys-forward-promotion.cjs fail 'forward conversion carries a Depends-On line and reverse restores it'; restored prerequisite retains BLOCKS [[Work_ship#^prj]]. Relation-label files do not touch project conversion or BLOCKS handling.

> **+1** by `bob-cli-ak.land` · 2026-10-21 10:36:42 EDT
> **Observed since:** 2026-10-21 10:26:32 EDT
>
> bob-cli-ak landing, consolidating ak.1 note 1, ak.2 note 1, ak.3 note 1: independent npm test on clean bob-plugins 3e014b9 still fails forward conversion carries a Depends-On line and reverse restores it; prerequisite retains BLOCKS [[Work_ship#^prj]] at test line 734. Same defect as this task; recurrence display changes do not alter project conversion.
>
> **References:** file:explicit:d5d1a0b22b67564637f53139

> **+1** by `bob-cli-aq.land` · 2026-10-23 08:08:18 EDT
> **Observed since:** 2026-10-23 07:55:13 EDT
>
> bob-cli-aq landing triage, proposing beads bob-cli-aq.1 note 1, aq.2 note 1, aq.3 note 1 (the latter cites am.6/a2.3 notes): independent npm test on unchanged bob-plugins 060395d reproduced forward conversion carries a Depends-On line and reverse restores it. Restored prerequisite retains BLOCKS [[Work_ship#^prj]]. This is the existing reverse-conversion defect, not a separate forward-conversion issue. Full suite 3456/3462 passed. No new duplicate task.
>
> **References:** file:explicit:0a34f570c8df4a1a3090c7f9

> **+1** by `bob-cli-as.land` · 2026-10-23 11:35:59 EDT
> **Observed since:** 2026-10-23 11:18:21 EDT
>
> bob-cli-as land agent: full npm test at bob-plugins master f5557ec fails 'forward conversion carries a Depends-On line and reverse restores it' (restored note keeps BLOCKS [[Work_ship#^prj]]); proposed by bob-cli-as.3/.4/.5/.6, reproduced on their clean bases 1b1a5ba, 22ec6b2, 973acea. Not caused by the Rotten Log epic.

## References

- file:explicit:9d8a34837f6498f5ee81a4e8
- file:explicit:d2f93586f3a04ed5c17275e1
- file:explicit:fcf6e006c27bd0600d8b345a
- file:explicit:b50fabd7793647c91cc93653
- file:explicit:c8d89bc75d79562000f004b3
- file:explicit:d5d1a0b22b67564637f53139
- file:explicit:0a34f570c8df4a1a3090c7f9

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7i: Reverse project conversion leaves the prerequisite's BLOCKS entry pointing at the trashed project's ^prj [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:7k][1] | Confirm matching baseline test failures and check whether existing reports accept corroboration | 1 |
| read-by | [agent:bob-cli-87.10][2] | Check whether the clean-base reverse-promotion test failure is already tracked | 1 |
| read-by | [agent:bob-cli-8w.2--1][3] | Check whether this clean-base plugin test failure is already tracked | 1 |
| read-by | [agent:bob-cli-8x.4][4] | Check whether the clean-base test failures already have tracked follow-up beads | 1 |
| read-by | [agent:bob-cli-9k.6][5] | Compare the clean-base npm test failure with this tracked plugin CI report | 1 |
| read-by | [agent:bob-cli-a0.10.1.2][6] | Check whether a clean-base plugin test failure already has a tracked task | 1 |
| read-by | [agent:bob-cli-a0.10.1.4][7] | Check whether the clean-base navigation forward-conversion failure is already tracked | 1 |
| read-by | [agent:bob-cli-a0.10.1.land--1][8] | Check whether the observed forward-promotion npm test failure duplicates this open CI report | 1 |
| read-by | [agent:bob-cli-a2.8--1][9] | Need any existing beads tracking the clean-base failures before documenting this phase gate | 1 |
| read-by | [agent:bob-cli-ak.1--1][10] | Confirm the known project conversion test failure matches existing task scope | 2 |
| read-by | [agent:bob-cli-an.6.6.6.3--1][11] | Need each failing test's existing owner and status to record phase evidence | 3 |
| read-by | [agent:bob-cli-an.6.6.land][12] | Lander bob-cli-an.6.6: rank candidates for the batch-4 successor epic | 1 |
| read-by | [agent:bob-cli-an.6.land][13] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-aq.1--1][14] | Confirm these existing task beads cover the clean-base npm failures before noting them on the phase | 1 |
| read-by | [agent:bob-cli-as.3][15] | Confirm existing bead tracks reproduced plugin test failures before recording phase follow-up | 1 |
| read-by | [agent:bob-cli-as.6][16] | Compare clean-base full-suite failures with existing reports before recording phase follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.7k/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-87.10/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8w.2.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-8x.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-9k.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-a0.10.1.2/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-a0.10.1.4/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a0.10.1.land.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a2.8.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ak.1.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.3.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-aq.1.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-as.3/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-as.6/README.md

<!-- sase:referenced-by:end -->
