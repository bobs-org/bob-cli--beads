# Bead: bob-cli-wc.8.5 — Finish bob-cli-wc.8 - record-note comma rewrite, live Record Link dates and cabinet fixes, and real-reply Mac record tests

[Bead Pages](../README.md) / [bob-cli-wc.8](bob-cli-wc.8.md) / bob-cli-wc.8.5

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.land.md) · **Assignee:** `bob-cli-wc.8.5.land`
**Created:** 2026-12-10 00:54:54 EST
**Plan:** [202612/record\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_finish.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/record_links_finish.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_finish.md

<!-- sase:links:end -->

## Description

On a record note, bob's capture-rewrite answers a typed comma with the record_ref alias, so Bob Mac Capture's comma restore and record_ref tip work against real bob. Record cards show real mention dates, pick the right snippet, scroll jumps in every view mode, and are deployed to the vault. The Mac's Return, comma, and A9 behavior is proven against real bob replies rather than hand-edited fixtures.

## Notes

[2026-12-10T08:50:55Z · bob-cli-wc.8.5.land] LAND REVIEW / TRIAGE: Read this epic and every note on phases bob-cli-wc.8.5.1, .2, and .3; none contains a PROPOSED FOLLOW-UP entry. No unrelated task proposal is being deferred to the tale. The optional Obsidian live pass (.2 note 1), Mac latency/end-to-end pass (.3 notes 1-3), and best-effort scratch compile are recorded limitations explicitly allowed by the plan; the reported macOS precommit run 48501904537 was independently confirmed green through Build/Test/Bundle/Launch/Install. Actual master 2d41843e run 48507414144 was still in progress during review. Three EPIC-CAUSED gaps remain: (1) .1 note 1 and 9f3c0f2c record rewrite-record-comma p95 5.711ms -> 9.406ms (+64.7%), exceeding the governing 20% regression limit with no recorded exception; remeasure comparable release binaries and optimize if confirmed. (2) In the current compiled plugin, recordLinkIndexMentionStamp on a stamped root followed by two sibling children returns the root date for child 1 but null for child 2: recordLinkIndexFirstLevelBulletLine stops at the equal-indent preceding sibling. Fix first-level ownership for nested mention dates/snippets. (3) CaptureModifierAliasTests feeds record-complete-record-ref-empty.json (query zzzz, cursor 22) to the bare-plus draft (cursor 18) and restores after waiting only for rewrite/arm, so it proves the pre-response window, not a settled truthful empty list. Generate an empty-album bare-plus fixture and wait for current completed empty response before Space/Escape. These stay epic work, not new tasks. Integration review: bob-cli 4aeec603 book overwrite has no overlap; plugin 72e83cbe and 8e1970cd/02bf9dcf/3117155a/8c0366ac/2b335af0 add chapter cabinet lifecycle/source behavior without editing Record Link code, and the combined record-walk/Links/chrome/chapters suites pass (84 tests). No later Mac commits than 2d41843e, no unfetched master drift in the three checkouts. No epic-symbol entries. Epic remains open; a medium tale will repair these gaps and own nested closeout.

[2026-12-10T08:53:35Z · bob-cli-wc.8.5.land] LAND REVIEW ADDENDUM: npm run build:check passed on bob-plugins 2b335af0. Explicit bob plugins list --repo <opened bob-plugins checkout> --no-pull reports bob-ledger-tools and bob-navigation-hotkeys drift (10 other plugins synced); the ledger-tools deploy is stamped as a dirty build from e50bf94f, while current committed sources include later chapter work. The repair tale includes guarded integration/deployment and baseline adoption per docs/develop/deployment.md; no force overwrite is authorized. This is deployment integration work, not a separate follow-up task. A medium tale, sase_plan_record_links_final_repairs.md, covers the three epic-caused corrections and explicitly owns wc.8.5 closeout followed by readiness review of plan parents wc.8 and wc.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md) | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 11 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9b0ae17`](https://github.com/bobs-org/bob-cli/commit/9b0ae17395f6c82fa5b6fdcaa8e8a73d465f0a6e) | perf(capture): skip album presentation reads for rewrite policy | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 04:57:37 EST |
| bob-mac-capture | [`bob-mac-capture@916b3f7`](https://github.com/bobs-org/bob-mac-capture/commit/916b3f7b34403033af5f3cd96bb70ef8a9b9f832) | test(mac-capture): verify settled record alias restoration | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 04:58:24 EST |
| bob-plugins | [`bob-plugins@60faef8`](https://github.com/bobs-org/bob-plugins/commit/60faef8dfd37222ae8868f1d6daf97c04009c2f6) | fix(ledger-tools): resolve record links across sibling bullets | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 04:59:06 EST |
| bob-cli | [`c9d70c0`](https://github.com/bobs-org/bob-cli/commit/c9d70c0567f4f2bf40192bf18237b10a76fa56d4) | perf(capture): buffer album frontmatter reads | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 05:11:24 EST |
| bob-mac-capture | [`bob-mac-capture@def4378`](https://github.com/bobs-org/bob-mac-capture/commit/def4378293521c58e17a36ed8c0c9394fd126364) | test(mac-capture): regenerate record link fixtures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 05:11:59 EST |
| bob-cli | [`77bd7a4`](https://github.com/bobs-org/bob-cli/commit/77bd7a41b81782abb9b835f99814adb4f8966282) | docs(capture): record comma rewrite gate results | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 05:43:22 EST |
| bob-cli | [`7f47361`](https://github.com/bobs-org/bob-cli/commit/7f47361e4678d1d3dcdf2f30b2db342278a81eb8) | docs(capture): scrub home path from performance report | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 06:30:15 EST |
| bob-mac-capture | [`bob-mac-capture@e900eb0`](https://github.com/bobs-org/bob-mac-capture/commit/e900eb07cdd826107acd49094dff656f3d23be99) | test(capture): align record tests with Bob 0.8.0 replies | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 06:30:51 EST |
| bob-cli | [`83c1d05`](https://github.com/bobs-org/bob-cli/commit/83c1d05ccc76ccbce5e2312663423819f65b2414) | test(refs): resync book fixture before rename | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 07:56:49 EST |
| bob-mac-capture | [`bob-mac-capture@ad10249`](https://github.com/bobs-org/bob-mac-capture/commit/ad10249420ecc865bfa90cf5efa87c6c586e71cf) | test(capture): align record fixtures and selection | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 07:57:28 EST |
| bob-mac-capture | [`bob-mac-capture@b7f4120`](https://github.com/bobs-org/bob-mac-capture/commit/b7f41204ccf6aec053583e37d928b7c9e16cac00) | test: report Bob calls in record capture failures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 09:32:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.2][1] | Need phase notes and final epic decisions for the assigned implementation | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][2] | Review the assigned record-links phase, notes, and completion requirements | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
