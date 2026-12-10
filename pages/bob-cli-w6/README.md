# Bead: bob-cli-w6 — Require a named parent for queued capture references

[Bead Pages](../README.md) / bob-cli-w6

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8t.plan.md) · **Assignee:** `bob-cli-w6.land`
**Created:** 2026-12-09 09:34:13 EST
**Plan:** [202612/require\_ref\_capture\_parent\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/require_ref_capture_parent_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md

<!-- sase:links:end -->

## Description

A `bob capture` item that would queue a new reference job must name its parent (`@route`, `@@route`, or `-r route`); otherwise the whole batch refuses with a coded, write-free `ref_parent_required` error. Bob Mac Capture asks for that parent with a picker that never offers an inbox and never takes Esc as permission to use the default. Google Keep pull, library hits, plain URL tasks, and a deliberately typed inbox route keep working as they do today.

## Notes

[2026-12-09T23:32:40Z · bob-cli-w6.land] LANDING AUDIT: Reviewed all notes on w6 (none at entry), w6.1 (#1), w6.2 (#1-12), and w6.3 (#1-2), original plan and all selected DECISIONS. Read implementation commits bob-cli c3340e04 and 5e5a1b0d; Mac da24d762 and 40306559. Reviewed intervening bob-cli changes c3340e04..5e5a1b0d (books, records, task freshness/close, prose, route scopes and docs) and Mac 367fe19c/a0631921/e65a72d0. Core queueable-verdict refusal is before item staging, explicit/global/forced parents and typed inbox remain legal, no-op verdicts still validate typed parents, listen hint omits default -P, Mac uses a Return-opened card with filter and descending item offsets, and release commit carries ! without version/changelog or memory edits. Historical Mac runner failures and test assertions were resolved by green pre-land 48403790112 plus exact-SHA 48403680148 on 40306559 per w6.2 #12. Remaining epic defects found in source: capture_targets::with_parent hard-codes four inbox stems and does not mirror is_inbox_note hierarchy/resolution (required parity test missing); capture_complete duplicates the reference predicate instead of sharing it; Mac cachedRouteCompletion ranks all cached rows without ref-context inbox filtering; noteRefParentOffer retains an old offer when newer same-draft analysis no longer needs a parent, and offer consumption ignores its generation. Missing required focused held-live-preview and sequential multi-URL coverage also remains. cargo fmt --check passes. just docs-check fails at json-outputs 6005/6000; f22e3139 had repaired the old route-scope overages, then w6.3 reintroduced this one. No just check/full run claimed in this audit. epic-symbols w6 reports none. Parent link is absent. Will propose a medium tale covering only these bounded repairs plus this epic closeout.

[2026-12-09T23:34:34Z · bob-cli-w6.land] FOLLOW-UP TRIAGE: w6.2 #3 -> new small bug bob-cli-wf for evaluate_run reporting hosted-runner acquisition cancellation as exit 1 instead of unverified exit 2; source reproduction used completed/failure workflow plus cancelled/no-step Mac job and both script twins are identical. bob-cli-th (discovery lag) and bob-cli-ok (test clock flakes) are adjacent, not duplicates; active epic and last-week task sweeps found no causal owner. w6.2 #9 -> declined as an independent task: held-live-preview coverage is explicitly required by this epic and retained in the repair tale. w6.3 #1 -> declined as an independent task: f22e3139 fixed the historical configuration/json overages; the current JSON 6005 recurrence is caused by w6.3 and retained in the tale, with corroboration on existing bob-cli-s2. No new memory record: decision_record=no. The remaining-work tale includes this epic normal close, symbol cleanup, available symvision check, and original plan status done; there is no parent at audit time.

[2026-12-10T00:18:45Z · bob-cli-wc.land] DISCOVERED ISSUE: just check fails deterministically on bob-cli master e14edbf7: lib test native::capture::tests::template::planning_each_template_matches_planning_its_expansion panics at src/native/capture/tests/template.rs:241 with 'bare URL references: 2 references need homes — @<route> on its own line files them all' for its 'bare URL references' case ({0} %t + two bare https URLs). Caused by 5e5a1b0d (bob-cli-w6.3, ref_parent_required), which updated tests/cli/capture/template.rs but not this lib test. Repro: cargo test -p bob-obsidian --lib planning_each_template_matches_planning_its_expansion. Found by bob-cli-wc.land during its landing just check (9372 passed, 1 failed).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-w6.1](bob-cli-w6.1.md) | bob-cli additive inbox facts, ref-context route ranking, and listen hint | ✓ closed | small | 2026-12-09 | 1 | 1 |
| [bob-cli-w6.2](bob-cli-w6.2.md) | Bob Mac Capture parent picker that never offers or defaults to an inbox | ✓ closed | medium | 2026-12-09 | 1 | 2 |
| [bob-cli-w6.3](bob-cli-w6.3.md) | bob-cli \`ref\_parent\_required\` planner refusal | ✓ closed | medium | 2026-12-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w6: Require a named parent for queued capture references [in_progress]"]
    n1["bob-cli-w6.1: bob-cli additive inbox facts, ref-context route ranking, and listen hint [closed]"]
    n2["bob-cli-w6.2: Bob Mac Capture parent picker that never offers or defaults to an inbox [closed]"]
    n3["bob-cli-w6.3: bob-cli `ref_parent_required` planner refusal [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w6.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w6.1/README.md) | [bob-cli-w6.1](bob-cli-w6.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-w6.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.2.md) | [bob-cli-w6.2](bob-cli-w6.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-w6.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w6.3/README.md) | [bob-cli-w6.3](bob-cli-w6.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-w6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.land.md) | [bob-cli-w6](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c3340e0`](https://github.com/bobs-org/bob-cli/commit/c3340e0440c9f59d93f4f09ddb7b52497025c0a4) | feat(capture): expose inbox facts and rank reference routes | [bob-cli-w6.1](bob-cli-w6.1.md) | 2026-12-09 10:42:50 EST |
| bob-mac-capture | [`bob-mac-capture@da24d76`](https://github.com/bobs-org/bob-mac-capture/commit/da24d7626effa03bde620ebb92549e4e2a887c21) | feat(mac-capture): File-under parent picker card that never offers inbox | [bob-cli-w6.2](bob-cli-w6.2.md) | 2026-12-09 14:48:33 EST |
| bob-mac-capture | [`bob-mac-capture@4030655`](https://github.com/bobs-org/bob-mac-capture/commit/4030655904234a155619c5a8e22e0b1a6c6fb5e4) | fix(mac-capture): retire alias tip while File-under waits for live preview | [bob-cli-w6.2](bob-cli-w6.2.md) | 2026-12-09 15:57:58 EST |
| bob-cli | [`5e5a1b0`](https://github.com/bobs-org/bob-cli/commit/5e5a1b0dbbfaa43742c88079600e67c88da4055d) | feat(capture)!: refuse queued references without a named parent | [bob-cli-w6.3](bob-cli-w6.3.md) | 2026-12-09 18:24:53 EST |
| bob-cli | [`06c63b9`](https://github.com/bobs-org/bob-cli/commit/06c63b945801c8b0b2e6b5e99d5f2886d6f80009) | fix(capture): repair ref-parent landing is\_inbox parity and reference predicate | [bob-cli-w6](README.md) | 2026-12-09 19:54:59 EST |
| bob-mac-capture | [`bob-mac-capture@e48f96d`](https://github.com/bobs-org/bob-mac-capture/commit/e48f96d9f0e1a8766a45a5b1074d161367184e4f) | fix(mac-capture): repair ref-parent landing warm-cache filter and offer lifecycle | [bob-cli-w6](README.md) | 2026-12-09 19:55:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w6.2--7][1] | Confirm parent epic stays open after closing only w6.2 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.2.md

<!-- sase:referenced-by:end -->
