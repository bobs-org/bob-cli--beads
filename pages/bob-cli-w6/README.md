# Bead: bob-cli-w6 — Require a named parent for queued capture references

[Bead Pages](../README.md) / bob-cli-w6

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8t.plan.md) · **Assignee:** `bob-cli-w6.land`
**Created:** 2026-12-09 09:34:13 EST · **Closed:** 2026-12-26 16:15:03 EST
**Plan:** [202612/require\_ref\_capture\_parent\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/require_ref_capture_parent_1.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-17l][2] | The epic whose landing this job cannot restart |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17l/README.md

<!-- sase:links:end -->

## Description

A `bob capture` item that would queue a new reference job must name its parent (`@route`, `@@route`, or `-r route`); otherwise the whole batch refuses with a coded, write-free `ref_parent_required` error. Bob Mac Capture asks for that parent with a picker that never offers an inbox and never takes Esc as permission to use the default. Google Keep pull, library hits, plain URL tasks, and a deliberately typed inbox route keep working as they do today.

## Notes

[2026-12-09T23:32:40Z · bob-cli-w6.land] LANDING AUDIT: Reviewed all notes on w6 (none at entry), w6.1 (#1), w6.2 (#1-12), and w6.3 (#1-2), original plan and all selected DECISIONS. Read implementation commits bob-cli c3340e04 and 5e5a1b0d; Mac da24d762 and 40306559. Reviewed intervening bob-cli changes c3340e04..5e5a1b0d (books, records, task freshness/close, prose, route scopes and docs) and Mac 367fe19c/a0631921/e65a72d0. Core queueable-verdict refusal is before item staging, explicit/global/forced parents and typed inbox remain legal, no-op verdicts still validate typed parents, listen hint omits default -P, Mac uses a Return-opened card with filter and descending item offsets, and release commit carries ! without version/changelog or memory edits. Historical Mac runner failures and test assertions were resolved by green pre-land 48403790112 plus exact-SHA 48403680148 on 40306559 per w6.2 #12. Remaining epic defects found in source: capture_targets::with_parent hard-codes four inbox stems and does not mirror is_inbox_note hierarchy/resolution (required parity test missing); capture_complete duplicates the reference predicate instead of sharing it; Mac cachedRouteCompletion ranks all cached rows without ref-context inbox filtering; noteRefParentOffer retains an old offer when newer same-draft analysis no longer needs a parent, and offer consumption ignores its generation. Missing required focused held-live-preview and sequential multi-URL coverage also remains. cargo fmt --check passes. just docs-check fails at json-outputs 6005/6000; f22e3139 had repaired the old route-scope overages, then w6.3 reintroduced this one. No just check/full run claimed in this audit. epic-symbols w6 reports none. Parent link is absent. Will propose a medium tale covering only these bounded repairs plus this epic closeout.

[2026-12-09T23:34:34Z · bob-cli-w6.land] FOLLOW-UP TRIAGE: w6.2 #3 -> new small bug bob-cli-wf for evaluate_run reporting hosted-runner acquisition cancellation as exit 1 instead of unverified exit 2; source reproduction used completed/failure workflow plus cancelled/no-step Mac job and both script twins are identical. bob-cli-th (discovery lag) and bob-cli-ok (test clock flakes) are adjacent, not duplicates; active epic and last-week task sweeps found no causal owner. w6.2 #9 -> declined as an independent task: held-live-preview coverage is explicitly required by this epic and retained in the repair tale. w6.3 #1 -> declined as an independent task: f22e3139 fixed the historical configuration/json overages; the current JSON 6005 recurrence is caused by w6.3 and retained in the tale, with corroboration on existing bob-cli-s2. No new memory record: decision_record=no. The remaining-work tale includes this epic normal close, symbol cleanup, available symvision check, and original plan status done; there is no parent at audit time.

[2026-12-10T00:18:45Z · bob-cli-wc.land] DISCOVERED ISSUE: just check fails deterministically on bob-cli master e14edbf7: lib test native::capture::tests::template::planning_each_template_matches_planning_its_expansion panics at src/native/capture/tests/template.rs:241 with 'bare URL references: 2 references need homes — @<route> on its own line files them all' for its 'bare URL references' case ({0} %t + two bare https URLs). Caused by 5e5a1b0d (bob-cli-w6.3, ref_parent_required), which updated tests/cli/capture/template.rs but not this lib test. Repro: cargo test -p bob-obsidian --lib planning_each_template_matches_planning_its_expansion. Found by bob-cli-wc.land during its landing just check (9372 passed, 1 failed).

[2026-12-26T14:58:54Z · bob-cli-w6.land] FOLLOW-UP TRIAGE (renewed landing): Re-read all 3 epic and 15 phase notes. No NO COMMIT entries. All three PROPOSED FOLLOW-UP entries accounted for. w6.2 #3 was already filed by this lander as bob-cli-wf, now closed done. Replayed the cancelled, no-step macOS job inside a failed workflow against both identical evaluate_run scripts. Both now report unverified (exit 2). No recurrence or new task. w6.2 #9 stays in this epic, so declined as a separate task. Mac e48f96d9 added both held-preview regressions and 8e077570 waits for the fake dry run to start. w6.3 #1 already has this lander's +1 on bob-cli-s2. Declined another task because f22e3139 fixed the earlier overages and 06c63b94 addressed the epic recurrence. After 09bcf91d5 split capture JSON out, count_words at 04fbdb1f7 measures configuration 5997, json-outputs 5829, json-capture 5994 of 6000. Later headroom requests 14s and 168 are separate. No decision record or memory edits per decision_record=no. Related 17l concerns recovery only, it is not a parent.

[2026-12-26T15:03:57Z · bob-cli-w6.land] LANDING RECHECK: Verified CLI c3340e044, 5e5a1b0db (!), 06c63b945 and Mac da24d762, 40306559, e48f96d9 against both plans, current sources and notes. w6 #3 was fixed in 28db1ef7f (bare URL template) and 4962489f9 (listen). Reviewed master since inception through CLI 04fbdb1f7 and Mac f2ee9c51, especially scopes, records/prose, videos, server filing, recipe splitting, TODO/preview timing and the question-submit guard. Current picker guards by generation/client and opens before that guard. The docs now describe the canonical hierarchy and default parse token. No --epic-symbol entries, no parent. ADDITIONAL TRIAGE: the general Mac Process normalization issue is independently owned by bob-cli-12m. Recorded +1 there with NFC/NFD offset evidence for w6.2 File under (Café prefix, 28/51 vs 29/52). No new transport task. Keep File under safe against mismatched draft bytes here.

REMAINING EPIC WORK: Used bob 0.10.0+281.g04fbdb1 in a throwaway vault containing sase and books areas. Two consecutive URL lines https://example.com/1 and https://example.com/2 refuse with insert_at [21,43]. After inserting " @sase" at 21 the next dry run treats line 2 as an invalid child, and so does applying both offsets in reverse. CRLF and a list after a separate task fail too. A blank line between URLs works. The splitter accepts bare URL and URL %l only. Tests assert the bytes or use @sase, never round-trip sequential single-newline picks through Bob. URL %l @ offers inboxes unlike URL @, and shell completion passes false for every reference. Preserve explicit home-scope menus per decisions:route-scopes-cover-task-homes. Mac rememberRefParent stores an unknown route when no matching cache row proves it eligible. The prior repair only simulates sequential choices in pure state and lacks the actual panel retry and same-draft replacements. Keep w6 open for one bounded repair and closeout tale.

[2026-12-26T15:38:54Z · bob-cli-w6.land] VERIFICATION: At 04fbdb1f7, sase tool run check 4a5fbd7ff36d2024eac75330b47a5d33 passed (18,341 passed, six ignored, including 33 passing CLI reference tests and the template regression). just docs-check with the matching installed Bob passed every gate, 450 tests. The installed binary and freshly built test binary both passed all eight explicit/global/forced/inbox/alias/listen parent previews and five identical dry-run/submit exit-2 refusal pairs with unchanged vault bytes and no queued job. Both reproduced the single-newline list splice and listen-completion failures from note 5. The existing tests miss them. The last upstream delta 690218681 concerns agent link docs only. Mac f2ee9c51 unchanged. No Swift edits or new Mac CI claimed in this audit. The remaining-work tale must complete w6 closeout after repair.

[2026-12-26T21:15:03Z · bob-cli-w6.land--1] LANDED plan:202612/finish_ref_parent_splices.md, the remaining work from notes 1 and 5.

BOB-CLI: a list row with one URL and one plain @route (optionally %l) now splits like a bare row, so Bob accepts the draft its own insert_at offsets produce. Picking one parent leaves item 2 at byte 49, the second pick queues both, and one parent for all works in descending order. CRLF, multibyte text, an excluded URL and %l are covered. Refusing batches write nothing. Inbox routes are hidden for `URL %l @`, `%l URL @` and shell completion. A batch scans the vault's parent notes once: previewing 20 links on 1,200 notes went from 931 ms to 69 ms. Old and new Bob compared over 1,853 drafts: 195 dry-run captures differ, and the old Bob had refused all 195.

MAC: File under remembers only a proven non-inbox parent, never applies offsets to different bytes, and drops an offer when the preview or vault changes. Panel tests cover edit, reanalysis and resumed submit using payloads generated by the real CLI.

CHECKS: `sase tool run check` on the final Rust code: run a5c536494569b527f1b332ce42b4407a FAILED in the library tests (the log rotated, so the test name is lost). On the same tree the library tests then passed alone (11,412 passed, 0 failed, 6 ignored) and run 2d5289096a341a6003956ff24ad320d9 passed. docs-check passed in bob-cli. In the Mac repo it passed with BOB_CLI_DIR set to this work; against bob-cli master at that time it failed on docs/develop/decisions.md, left stale by d345828de (noted on bob-cli-17p.1). Mac check-scripts, docs-test, portable-check (4,078 tests, 2 skipped, 0 failures), scratch bundle and typecheck passed.

MACOS GATE: pre-land run 52003576775 passed every required job and step (snapshot 865859be1b0660e15cfbf9a6681bc6bef2d31ddb, identical to the files being committed). CaptureFileUnderPanelTests 30, CaptureRefFileUnderTests 30 and BobProcessClientTests 145 all passed. The post-push --landed check is still to run and is outside this close.

TIMING: with 500 targets the picker opens in 1.1 ms (budget 100) and filters in 0.7 ms (budget 16). Bob lanes, old to new, p50/p95 ms over 100 interleaved runs: parse-plain 10.4/12.3 to 10.3/13.2; complete-at 10.5/13.4 to 12.0/14.0; capture-targets 8.1/10.4 to 8.1/10.4; dry-run-article 13.9/17.6 to 14.0/18.2. All are under the 20% limit. Preview time inside the Mac app was not measured directly against its 150 ms budget.

DRIFT: reviewed bob-cli af291b860..a86803d0d (4 commits: question

… and 549 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-w6.1](bob-cli-w6.1.md) | bob-cli additive inbox facts, ref-context route ranking, and listen hint | ✓ closed | small | 2026-12-09 | 1 | 1 |
| [bob-cli-w6.2](bob-cli-w6.2.md) | Bob Mac Capture parent picker that never offers or defaults to an inbox | ✓ closed | medium | 2026-12-09 | 1 | 2 |
| [bob-cli-w6.3](bob-cli-w6.3.md) | bob-cli \`ref\_parent\_required\` planner refusal | ✓ closed | medium | 2026-12-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w6: Require a named parent for queued capture references [closed]"]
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
| [bbugyi200.apollo.bob-cli-w6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.land.md) | [bob-cli-w6](README.md) | 6 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c3340e0`](https://github.com/bobs-org/bob-cli/commit/c3340e0440c9f59d93f4f09ddb7b52497025c0a4) | feat(capture): expose inbox facts and rank reference routes | [bob-cli-w6.1](bob-cli-w6.1.md) | 2026-12-09 10:42:50 EST |
| bob-mac-capture | [`bob-mac-capture@da24d76`](https://github.com/bobs-org/bob-mac-capture/commit/da24d7626effa03bde620ebb92549e4e2a887c21) | feat(mac-capture): File-under parent picker card that never offers inbox | [bob-cli-w6.2](bob-cli-w6.2.md) | 2026-12-09 14:48:33 EST |
| bob-mac-capture | [`bob-mac-capture@4030655`](https://github.com/bobs-org/bob-mac-capture/commit/4030655904234a155619c5a8e22e0b1a6c6fb5e4) | fix(mac-capture): retire alias tip while File-under waits for live preview | [bob-cli-w6.2](bob-cli-w6.2.md) | 2026-12-09 15:57:58 EST |
| bob-cli | [`5e5a1b0`](https://github.com/bobs-org/bob-cli/commit/5e5a1b0dbbfaa43742c88079600e67c88da4055d) | feat(capture)!: refuse queued references without a named parent | [bob-cli-w6.3](bob-cli-w6.3.md) | 2026-12-09 18:24:53 EST |
| bob-cli | [`06c63b9`](https://github.com/bobs-org/bob-cli/commit/06c63b945801c8b0b2e6b5e99d5f2886d6f80009) | fix(capture): repair ref-parent landing is\_inbox parity and reference predicate | [bob-cli-w6](README.md) | 2026-12-09 19:54:59 EST |
| bob-mac-capture | [`bob-mac-capture@e48f96d`](https://github.com/bobs-org/bob-mac-capture/commit/e48f96d9f0e1a8766a45a5b1074d161367184e4f) | fix(mac-capture): repair ref-parent landing warm-cache filter and offer lifecycle | [bob-cli-w6](README.md) | 2026-12-09 19:55:49 EST |
| bob-cli | [`4b1e443`](https://github.com/bobs-org/bob-cli/commit/4b1e443c8a7a315c85d8e78ead680b81ef1766d3) | docs(capture): clarify inbox detection and when a reference needs a parent | [bob-cli-w6](README.md) | 2026-12-26 10:39:56 EST |
| bob-cli | [`1e4e7f7`](https://github.com/bobs-org/bob-cli/commit/1e4e7f7025339526a7ddae2e902512ace53ab8e5) | fix(capture): accept a parent on each row of a pasted URL list | [bob-cli-w6](README.md) | 2026-12-26 16:19:49 EST |
| bob-mac-capture | [`bob-mac-capture@18b3315`](https://github.com/bobs-org/bob-mac-capture/commit/18b3315e120d911039865d6c48e03b53025a4890) | fix(capture): only insert a File under parent where Bob's offsets still fit | [bob-cli-w6](README.md) | 2026-12-26 16:20:29 EST |
| bob-cli--plans | [`bob-cli--plans@eabd649`](https://github.com/bobs-org/bob-cli--plans/commit/eabd6490e6224e6d6842ff7321b52b1557408471) | docs(plans): mark the capture reference parent epic done | [bob-cli-w6](README.md) | 2026-12-26 16:21:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w6.2--7][1] | Confirm parent epic stays open after closing only w6.2 | 1 |
| read-by | [agent:bob-cli-w6.land][2] | Verify renewed landing notes and latest decisions before writing remaining-work tale | 4 |
| read-by | [agent:bob-cli-wa.6--1][3] | See if named-parent capture work explains the template test failure | 1 |
| read-by | [agent:bob-cli-wc.8.5.land][4] | Confirm prior root landing outcome still stands | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-wa.6.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wc.8.5.land/README.md

<!-- sase:referenced-by:end -->
