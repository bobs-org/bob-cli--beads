# Bead: bob-cli-5p — RECURRING walk tier so due recurring tasks reach the \]s morning review

[Bead Pages](../README.md) / bob-cli-5p

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0yb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0yb.md) · **Assignee:** `bob-cli-5p.land`
**Created:** 2026-10-08 11:03:15 EDT · **Closed:** 2026-10-08 12:56:34 EDT
**Plan:** [202610/recurring\_review\_tier.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/recurring_review_tier.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/recurring_review_tier.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/recurring_review_tier.md

<!-- sase:links:end -->

## Description

Every open, visible, non-checklist recurring task whose occurrence date has arrived walks in a new RECURRING commitment tier of the ]s review (CLI, ledger footer, and nav notices alike), is never stamped, and leaves the walk only when it is completed, rescheduled past today, linked to Today, or cancelled through Obsidian Tasks, with no change to stamps, buckets, chips, READY, the ready cap, or PRE/POST checklist rows.

## Notes

[2026-10-08T16:05:05Z · bob-cli-5p.4] Bryan's RECURRING checklist: 1) Reload Obsidian. 2) [S, then walk. 3) At RECURRING expect 4 overdue rows (cash.md:23 25d, recur.md:20 13d, recur.md:7 8d, recur.md:14 7d) + RECUR 4 footer group. 4) 'Apply for unemployment every Sunday!' is ~4 occurrences behind — reschedule to next Sunday or cancel via Obsidian Tasks. 5) Alt+F and Ctrl+Alt+F on RECURRING write nothing. 6) Ctrl+Enter completes and moves on. 7) 'Commitments done' only after RECURRING is clear or skipped.

[2026-10-08T16:18:01Z · bob-cli-5p.land] FOLLOW-UP TRIAGE: Read every child and every note. bob-cli-5p.1 #1, .2 #2, .3 #1, and .4 #1 are one deferred memory proposal: created sized small memory task bob-cli-5q and marked ready, preserving memory_records=no and all prohibited-memory boundaries. bob-cli-3y was examined and is related but not a duplicate: it owns tracker scope/cadence; added a related link so both workers coordinate supersession of review-walk-is-tiered. bob-cli-5p.2 #1 and .3 #2 are one pre-existing CI proposal: reproduced both picker-single P2 failures twice, confirmed nav/test files are byte-identical before/after ledger commit 9233b0c, and created small CI task bob-cli-5r (fixed preview baseDate versus live writer date; evidence file:explicit:d973ed74834aac4768839e70). Searches across all statuses, last-week task sweep, and active-epic review found no duplicate or causally owning other active epic. No proposal was dropped; repeated proposals were consolidated. These are separate follow-ups rather than remaining feature work; the approved memory_records=no branch specifically requires separate memory tracking.

[2026-10-08T16:19:45Z · bob-cli-5p.land] LAND AUDIT BEFORE REPAIR TALE: Read epic, all four closed children and all notes, plan:202610/recurring_review_tier.md, Rust commit 56a5e68 and ledger commit 9233b0c, implementation/evaluator/scan/CLI/footer/namespace/nav sources and vectors. DECISIONS remain before_tickler, ctrl_alt_f=refuse, memory_records=no. Rust and ledger implementations are present, existing focused JS freshness/nav/card tests pass 320/320, build:check + validate pass 6/6. Installed bob is schema 11, no recurring_undated warnings; live queue had remaining recur.md occurrences with exact 2026-09-30/2026-10-01 dates and 8/7 overdue days while Bryan handles rows; BOB_NOW=2026-10-09 keeps gtd_daily.md rows in PRE/POST. Morning review contains the approved recurring answer text and vault-sync reports matching local/remote SHA and no errors. After fetching both origins, no non-epic commits follow the first Rust/ledger epic commits on master/base, so no additional landed feature needs integration; preserve the existing return-to-current-review-task navigation from 2e2ce32. REMAINING EPIC WORK: reported nav commit 515e2e0 is absent from linked checkout and fetched origin, and stitch:515e2e0 reports missing; current source lacks recurring recognition, capability, commitment counting, notices/refusal path, and recurring resolution predicate. Deployed nav matches the incomplete master at 2.13.0 (ledger matches 1.36.0), confirming rollout undid or missed the reported nav work. Also reproduced JS hidden recurring ^ref mismatch: freshnessRowFromTask marks a #hide recurring ^ref laneVisible=true and evaluator returns recurring, whereas Rust CLI excludes the identical task. Correct the JS hide exemption for recurring rows with parity tests. These defects remain this epic work and are the only repair-tale scope. epic-symbols reports no entries; epic has no parent bead. Follow-up outcomes are recorded in the prior triage note (5q memory; 5r CI).

[2026-10-08T16:56:26Z · 0ye] LAND CORRECTION: restored the missing RECURRING nav (capability, machine tier, commitment count, refusal notice, resolution table) and the hidden-recurring ^ref parity fix. Final deployed versions: bob-navigation-hotkeys 2.14.0, bob-ledger-tools 1.36.1 (both main.js and manifests identical to checkout). Live check: schema 11, walk 0, ten-key by_tier with recurring 0, no warnings; Bryan handled all four census rows. BOB_NOW=2026-10-09 keeps gtd_daily rows in PRE/POST. Supersedes the version/count expectations in the earlier audit note; follow-ups stay bob-cli-5q (memory) and bob-cli-5r (CI roll-decay).

[2026-10-08T16:56:34Z · 0ye] Sources: bob-cli Rust 56a5e68 (schema 11, overlay, RC1-RC12) plus new hidden-ref parity regression; bob-plugins nav repair (470 capability/machine-tier/commitment/cursor, 480 landing notice, 520 Alt+F refusal, 538 resolution table) and ledger 160 hide-exemption fix, with nav/task-card/card tests, ledger parity tests, and Rust parity test. All-note verification: four phases closed, triage outcomes hold (5q memory ready, 5r CI ready, 3y related). Restored nav and hidden-reference parity from the repair tale; no post-start drift (HEADs still 56a5e68/9233b0c at implementation). Tests: focused JS freshness/nav/recurring 138/138, plugin suite 2233/2235 with only the two 5r roll-decay nodes, Rust freshness 45/45 plus recurring 4/4, just check green on rerun (one flaky fetch failure passed alone). Deployed nav 2.14.0 and ledger 1.36.1 via bob plugins sync, both byte-identical; live schema 11 walk 0 recurring 0 no warnings, next-day PRE/POST intact. Follow-ups 5q and 5r unchanged. epic-symbols clean.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-5p.1](bob-cli-5p.1.md) | Contract, Rust evaluator, and bob freshness CLI | ✓ closed | medium | 2026-10-08 | 1 | 1 |
| [bob-cli-5p.2](bob-cli-5p.2.md) | bob-ledger-tools evaluator, footer, and freshness namespace v9 | ✓ closed | medium | 2026-10-08 | 1 | 1 |
| [bob-cli-5p.3](bob-cli-5p.3.md) | Navigation Hotkeys tier handling and recurring answers | ✓ closed | medium | 2026-10-08 | 0 | 0 |
| [bob-cli-5p.4](bob-cli-5p.4.md) | Install, deploy, vault closeout text, memory, and live check | ✓ closed | small | 2026-10-08 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5p: RECURRING walk tier so due recurring tasks reach the ]s morning review [closed]"]
    n1["bob-cli-5p.1: Contract, Rust evaluator, and bob freshness CLI [closed]"]
    n2["bob-cli-5p.2: bob-ledger-tools evaluator, footer, and freshness namespace v9 [closed]"]
    n3["bob-cli-5p.3: Navigation Hotkeys tier handling and recurring answers [closed]"]
    n4["bob-cli-5p.4: Install, deploy, vault closeout text, memory, and live check [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n4
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-5p.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5p.1/README.md) | [bob-cli-5p.1](bob-cli-5p.1.md) | 1 |
| [bbugyi200.athena.bob-cli-5p.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5p.2/README.md) | [bob-cli-5p.2](bob-cli-5p.2.md) | 1 |
| [bbugyi200.athena.bob-cli-5p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5p.land.md) | [bob-cli-5p](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`56a5e68`](https://github.com/bobs-org/bob-cli/commit/56a5e68811203a90e2b774fb9ad20dcdfd27ba07) | feat(freshness): add RECURRING walk tier for due recurring tasks | [bob-cli-5p.1](bob-cli-5p.1.md) | 2026-10-08 11:23:29 EDT |
| bob-plugins | [`bob-plugins@9233b0c`](https://github.com/bobs-org/bob-plugins/commit/9233b0cb717b3d09ba2de3da60a1eeb4528e4a22) | feat(ledger-tools): add RECURRING freshness tier with overlay, queue and footer | [bob-cli-5p.2](bob-cli-5p.2.md) | 2026-10-08 11:39:17 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0ye--1][1] | verify epic status before closing after implementing recurring_review_landing plan | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0ye.md

<!-- sase:referenced-by:end -->
