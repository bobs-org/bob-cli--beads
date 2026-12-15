# Bead: bob-cli-oz — (( task links in Bob's prose prompts

[Bead Pages](../README.md) / bob-cli-oz

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.ff` · **Assignee:** `bob-cli-oz.land`
**Created:** 2026-11-21 17:39:51 EST · **Closed:** 2026-11-22 12:20:16 EST
**Plan:** [202611/prompt\_task\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/prompt_task_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/prompt_task_links.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/prompt_task_links.md

<!-- sase:links:end -->

## Description

Typing (( in every Bob prose prompt that already completes [[ (S1–S16) opens the LINK band's tasks mode. It inserts bob's exact [[target#^id]] link to any vault task, names an ID-less task in place with one explicit write, never submits the prompt early, and never moves focus out of the field.

## Notes

[2026-11-22T13:20:42Z · bob-cli-oz.land] LANDING TRIAGE (bob-cli-oz.land) of every PROPOSED FOLLOW-UP:
(1) oz.1#1 docs-check test_contracts.py failures — declined: already fixed on master; uv run --project tools/docs python -m pytest tools/docs/tests/test_contracts.py passes 8/8 at e4ee55bd.
(2) oz.2#1, oz.3#2, oz.4#1, oz.5#1, oz.6#1 published-URL false positive at podcast/feed.rs:70 — declined: fixed in 2f4fef6d (url_mentions_ignore entry) by the bob-cli-os landing.
(3) oz.2--2#2, oz.4#3, oz.7#7 ledger-tools 25 ms wall-clock budgets under parallel npm test — corroborated with +1 on bob-cli-km (event-link-times) and bob-cli-io (frees-marks); not caused by this epic.
(4) oz.3#2, oz.7#3/#4 plugin-apis.md 8401/8000 word warning — corroborated with +1 on bob-cli-ob; nav docs are back under the 6000-word cap.
(5) oz.2--2#2 clean-base offer_close/vectors.json ENOENT — declined: clean-base worktree artifact, absent from the real tree.
(6) oz.7#3 apollo ENOSPC — declined as a bead: host capacity, not a repo defect (apollo root still 100% full, 132 MB free at landing); reported to Bryan. Live e2e runs belong on athena.
(7) oz.4#4 nav sync refusal — resolved by oz.4 note #6 (Bryan-approved force sync).
(8) oz.7#6 stale bob-mail vault build — resolved by the lander: bob plugins sync -p bob-mail succeeded without -F because commit c2e28ca holds the stamped bundle byte for byte; the vault now has the S13 links/tasks wiring (bob-mail 0.3.0 synced).
EPIC-CAUSED, remaining epic work (planned as a lander tale):
(a) oz.7#2 S15 Enter-save timeout — root cause: 189e commitName re-arms the held-Enter swallow after the async session.name() resolves; when Enter's keyup arrived during a vault.process write, swallowEnter stays true and the next Enter (the submit) is eaten. Explains the S14 double-Enter and S15 recordApplyTyped harness fallbacks.
(b) 189e NAME handleKeydown and backOut ignore namePending, so a second Enter during the write starts a second commitName and Esc changes the stage mid-write (plan: any key while the write is in flight is swallowed).
(c) oz.4#2 S6: naming an ID-less sibling successor row from the cancel reason changes its line digest, so its staged verdict refuses with changed_identity (T11).
(d) oz.7#1 live NAME Esc ladder never exercised in real Obsidian; the walkthrough skipped Esc-from-NAME.
(e) Plan T9 perf gate for api.taskLinks (open ≤50 ms, rank ≤12 ms over 5,000 tasks, no vault reads in rank) was never added to test:perf; rank() maps every ranked row through publicRow per keystroke.

[2026-11-22T14:50:41Z · fi] Completion resumed at user request. Reviewed the approved epic and landing tale plus bob-plugins commit 65fce228: landing items 1-3 are already implemented; remaining work is the stricter real-Obsidian Esc/save walkthrough, performance verification, version bumps, deployment, and close. The existing T9 API gate passes on athena; apollo remains over budget (open 66 ms, p95 22 ms). This turn strengthens T9 to open with all 5,000 rows and closes sampled sessions, bounds query-title caching, invalidates guards when prompt subjects change, adds guard/title regression tests, removes Enter-save and direct-value redo fallbacks, and adds real Esc/Ctrl+[ ladder assertions. Versions prepared: nav 2.107.0, block-id-prompt 1.45.0. Full build/test/live/docs verification is being handed to a SASE monitor; do not close before its results and deployment checks. No epic-symbol entries; shared prose vectors remain byte-identical. Mac phase oz.6 records 2,677 portable tests and exact-snapshot macOS gate success; no Mac code change is needed.

[2026-11-22T15:13:12Z · fi--1] Monitor recovery: original unit run passed 8644 tests with 4 skips; T9 and live walk failed. Inspected live failure screenshots: all but S6 retained stale is-naming styling after returning to the list; fixed 189d to toggle the class and pinned it in the controller test. S6 had a real native Scope Escape defect: its reason field omitted modal.scope, so Modal close/repaint blurred and committed the reason; now passes the scope and routes onEscapeKey through NAME/list/reason restoration, with a real registration-order regression. Focused API/controller tests passed 41/41 before the latest projection cache; successor/controller tests also pass. API optimization keeps canonical snapshot order, uses stable score buckets and row-identity caches, defers title rendering with shared enumerable accessors, bounds query title caches, invalidates dynamic subject guards, and reuses the last unchanged public result. T9 still needs fresh verification after the latest public-result cache (earlier iterations open ~33-36ms, rank varied above 12ms on athena; budgets unchanged, visible title reads included). Added ranking differential and deferred snapshot/serialization tests. Local docs collision was two ignored, provenance-stamped generated index pages with a lost ownership manifest; preserved those at .git/oz-evidence/*-index.md and removed only the generated copies for reassembly. No epic-symbol entries; just symvision recipe is absent. Next monitor rebuilds, full npm test/serial perf, validate, strict live walk, source startup smoke, and docs check; deployment/post-sync smoke and plan status/closure remain mandatory.

[2026-11-22T17:10:32Z · fn] Approved finish_bob_cli_oz implementation is complete and verified on final source. Added lazy enumerable memoized titleParts, a bounded per-term tier LRU with safe prefix narrowing (including surrogate-mode transition), and isolated cached snapshot decoration for the open budget. Focused tests 99/99. Final athena npm test: 8664 unit tests, 8659 pass, 4 skip, only allowed frees-marks failure (39 ms/25 ms); perf 17/17. Three consecutive separate perf runs 17/17 each: open/warm-p95/typed-p95 ms = 33.34/8.86/7.01, 21.42/4.53/7.17, 22.89/9.38/7.20. Validate 12/12. Final live walk /tmp/oz-finish.Ue00PF/walk.json: pass, 8 surfaces, 142 checks, 0 failures/exceptions, mentions round-trip. Startup smoke PASS. Docs all implemented gates pass, 447 tests and 1 optional skip. Block ID Prompt 1.45.0 deployed normally and is synced. Navigation 2.107.0 remains blocked by the abandoned incomplete stamp from 6b829ab1 at 2026-11-22T16:36:10Z; normal and clean-checkout recovery both refuse. No force used. A pinned, state-checked forced-sync approval gate is required by repo policy before repair; plan stays wip and epic stays open until that repair. Apollo post-sync smoke is unrun (exit 2, no Obsidian executable), not a deployed-vault pass. Evidence file:explicit:9c6bae5989e283ddb6d9994b; prepared close note file:explicit:122acef75eaa97414f513f57. Initial unrelated timing failures corroborated on io, m1, ej, f8 with file:explicit:188a5892081fc88c43d02905. Epic symbols none; no symvision recipe.

[2026-11-22T17:20:16Z · fn--1] Completion evidence for bob-cli-oz (2026-11-22).

Prior landing evidence from the approved completion/landing plans and epic notes: the land agent checked all seven closed phases against source, shared prose vectors are byte-identical across bob-cli and bob-plugins (rechecked here with cmp), and post-epic commits were reviewed without conflicts. This turn used bob-plugins 9b4bc2ca, including landing commits 65fce228 and 6b829ab1; the unrelated later conflict-copy filter is retained. bob-mail 0.3.0 remains synced, including S13 task-link wiring.

Epic note #1 triage remains resolved as recorded: the docs-contract and URL false positives were already fixed; the clean-base offer_close fixture report was an isolated worktree artifact; apollo ENOSPC was host capacity; the earlier nav refusal and bob-mail deploy were resolved; known ledger timing flakes belong to bob-cli-km/bob-cli-io and the plugin-apis docs budget to bob-cli-ob. Landing items 1-4 fix post-NAME Enter, pending-write key swallowing, ID-less sibling subjects, stale NAME styling, native Scope Escape, and the real Esc/Ctrl+[ ladder with Enter-save workarounds removed.

This completion adds lazy own enumerable memoized titleParts with shared accessors; a 32-term LRU of Int8Array scores with safe prefix narrowing and refresh invalidation; and fresh-copy snapshot decoration reuse to put session open comfortably in budget. Unicode differential tests found and now pin the existing scorer's lone-surrogate/pair mode transition, which must not narrow from an incompatible prefix. The editor scorer is unchanged, every ranked row is returned, guards stay fresh, and no budget or assertion was weakened. The new typed gate times every prefix in five fresh sessions per sequence and reads three visible titles.

Final focused tests: 99/99. Full athena npm test: 8,664 unit tests, 8,659 passed, four skipped, one allowed failure (frees-marks 39 ms versus 25 ms, bob-cli-io); all 17 serial perf tests passed. Three consecutive separate npm run test:perf runs passed 17/17 each. Session-open / warm-keystroke-p95 / typed-keystroke-p95 milliseconds: run 1 = 33.34 / 8.86 / 7.01; run 2 = 21.42 / 4.53 / 7.17; run 3 = 22.89 / 9.38 / 7.20. Final apollo informational perf: all four pass, 35.01 / 7.00 / 10.00 ms. Filtering makes zero vault reads. Final validate: 12/12 plugins valid. Earlier unrelated viewport and dependency-stage timing failures passed the final full run; evidence was corroborated on existing bob-cli-ej, bob-cli-m1, bob-cli-io, and bob-cli-f8, artifact file:explicit:188a5892081fc88c43d02905.

Final live walk on athena: /tmp/oz-finish.Ue00PF/walk.json; pass:true, eight surfaces, 142 checks, zero failures and console exceptions, mention round-trip present with no Task Link/relation. Screenshots: /tmp/oz-finish.Ue00PF/shots. Startup smoke /tmp/oz-finish.Ue00PF/smoke.json: PASS, layout-ready 338 ms, peak heap 57.5 MiB, zero exceptions/rejections/crash artifacts. Exact tested main.js SHA256: block-id-prompt 33553b3bfbf64bc67373bb9b652701bf967b3279629ad55b5981907942917f70; navigation 57bd0a628e3fa3c177932efb6441f91e21be37cd5312cafb4444b650bf0699c5. Raw final checks are in athena:/tmp/

… and 2196 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-oz.1](bob-cli-oz.1.md) | bob capture-complete --task-links: (( in plain prose, with shared prose vectors | ✓ closed | small | 2026-11-21 | 1 | 1 |
| [bob-cli-oz.2](bob-cli-oz.2.md) | block-id-prompt api.taskLinks v1: prose detector, ranked session, and safe ID naming | ✓ closed | medium | 2026-11-21 | 1 | 1 |
| [bob-cli-oz.3](bob-cli-oz.3.md) | proseField v2: the tasks mode of the LINK band, the NAME stage, and the real-Obsidian spike | ✓ closed | medium | 2026-11-21 | 1 | 1 |
| [bob-cli-oz.4](bob-cli-oz.4.md) | Task-bearing prompts S1–S12: subject guards, host safety, prose lint | ✓ closed | medium | 2026-11-21 | 1 | 1 |
| [bob-cli-oz.5](bob-cli-oz.5.md) | Intention Card, Record Card, and Task from email (S13–S15) | ✓ closed | medium | 2026-11-21 | 1 | 1 |
| [bob-cli-oz.6](bob-cli-oz.6.md) | Mac Pull-In reason: the tasks mode and NAME stage, plus Return never confirms while the band is open | ✓ closed | medium | 2026-11-21 | 1 | 1 |
| [bob-cli-oz.7](bob-cli-oz.7.md) | Real-Obsidian walkthrough, mention round-trip, and screenshots | ✓ closed | small | 2026-11-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-oz: (( task links in Bob's prose prompts [closed]"]
    n1["bob-cli-oz.1: bob capture-complete --task-links: (( in plain prose, with shared prose vectors [closed]"]
    n2["bob-cli-oz.2: block-id-prompt api.taskLinks v1: prose detector, ranked session, and safe ID naming [closed]"]
    n3["bob-cli-oz.3: proseField v2: the tasks mode of the LINK band, the NAME stage, and the real-Obsidian spike [closed]"]
    n4["bob-cli-oz.4: Task-bearing prompts S1–S12: subject guards, host safety, prose lint [closed]"]
    n5["bob-cli-oz.5: Intention Card, Record Card, and Task from email (S13–S15) [closed]"]
    n6["bob-cli-oz.6: Mac Pull-In reason: the tasks mode and NAME stage, plus Return never confirms while the band is open [closed]"]
    n7["bob-cli-oz.7: Real-Obsidian walkthrough, mention round-trip, and screenshots [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n1 -.-> n6
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n7
    n5 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-oz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-oz.1/README.md) | [bob-cli-oz.1](bob-cli-oz.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-oz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-oz.2.md) | [bob-cli-oz.2](bob-cli-oz.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-oz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-oz.3/README.md) | [bob-cli-oz.3](bob-cli-oz.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-oz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-oz.4/README.md) | [bob-cli-oz.4](bob-cli-oz.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-oz.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-oz.5/README.md) | [bob-cli-oz.5](bob-cli-oz.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-oz.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-oz.6/README.md) | [bob-cli-oz.6](bob-cli-oz.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-oz.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-oz.7/README.md) | [bob-cli-oz.7](bob-cli-oz.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-oz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-oz.land.md) | [bob-cli-oz](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`145b00d`](https://github.com/bobs-org/bob-cli/commit/145b00d50e56a47c2a288a9405d044956b2e0ced) | feat(capture): complete (( task links in plain prose with capture-complete -L -T | [bob-cli-oz.1](bob-cli-oz.1.md) | 2026-11-21 23:26:26 EST |
| bob-plugins | [`bob-plugins@a346fd2`](https://github.com/bobs-org/bob-plugins/commit/a346fd2f3bfbae27296535fb3075c3b15b4812f3) | feat(block-id-prompt): add task links API | [bob-cli-oz.2](bob-cli-oz.2.md) | 2026-11-22 00:02:06 EST |
| bob-mac-capture | [`bob-mac-capture@355cfd9`](https://github.com/bobs-org/bob-mac-capture/commit/355cfd99e85fbd34ff45e418aeaf7d85ed9121e2) | feat(capture): complete (( task links in the Pull-In reason LINK band | [bob-cli-oz.6](bob-cli-oz.6.md) | 2026-11-22 00:20:04 EST |
| bob-plugins | [`bob-plugins@6a2f6ce`](https://github.com/bobs-org/bob-plugins/commit/6a2f6ce5c8eb38f2f8c4265f00d9322c058341b6) | feat(nav): add tasks mode to proseField LINK band with in-band NAME stage | [bob-cli-oz.3](bob-cli-oz.3.md) | 2026-11-22 00:44:26 EST |
| bob-plugins | [`bob-plugins@577b3cc`](https://github.com/bobs-org/bob-plugins/commit/577b3cc615da328a5361e27500a524ac70b6417a) | feat(nav): declare task subjects for (( in S1-S12 prompts and keep host writes safe | [bob-cli-oz.4](bob-cli-oz.4.md) | 2026-11-22 01:23:02 EST |
| bob-plugins | [`bob-plugins@c1d8d19`](https://github.com/bobs-org/bob-plugins/commit/c1d8d1989a413d672dcd4d6477b562959f9a0181) | feat(prompts): wire task links into card surfaces | [bob-cli-oz.5](bob-cli-oz.5.md) | 2026-11-22 01:25:12 EST |
| bob-plugins | [`bob-plugins@12da82a`](https://github.com/bobs-org/bob-plugins/commit/12da82af7b3a9eedc7567f962fe55b845f0e466e) | feat(nav): add real-Obsidian (( walkthrough and peel one prose layer per Escape | [bob-cli-oz.7](bob-cli-oz.7.md) | 2026-11-22 08:09:10 EST |
| bob-plugins | [`bob-plugins@65fce22`](https://github.com/bobs-org/bob-plugins/commit/65fce2281dca17551bed7b6ae1985196f66a5ff0) | feat(nav): land prompt task-links follow-ups items 1-3 plus tests, docs, perf harness | [bob-cli-oz](README.md) | 2026-11-22 08:48:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-oz.4][1] | epic overview and notes | 1 |
| read-by | [agent:fi--1][2] | Identify remaining landing and close requirements | 2 |
| read-by | [agent:fn][3] | Read landing history and closure requirements before implementing approved completion plan | 2 |
| read-by | [agent:fn--1][4] | Confirm all descendants closed and inspect epic-symbols before approved final closure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oz.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.fi.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.fn/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.fn.md

<!-- sase:referenced-by:end -->
