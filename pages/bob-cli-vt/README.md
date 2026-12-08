# Bead: bob-cli-vt — Copy card: copy the bullet's link with B

[Bead Pages](../README.md) / bob-cli-vt

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1l6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1l6.md) · **Assignee:** `bob-cli-vt.land`
**Created:** 2026-12-08 06:53:33 EST · **Closed:** 2026-12-08 09:19:34 EST
**Plan:** [202612/copy\_card\_bullet\_link.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/copy_card_bullet_link.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/copy_card_bullet_link.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/copy_card_bullet_link.md

<!-- sase:links:end -->

## Description

Cmd+Y then B copies the canonical block link of the list item under the cursor (bank rows, notebook notes, note bullets under tasks), and a note bullet with no ID is named through the pre-filled Block ID prompt and copied in one gesture, without disturbing any existing Copy card key, row, or invariant.

## Notes

[2026-12-08T13:37:52Z · bob-cli-vt.land] LANDING AUDIT / FOLLOW-UP TRIAGE: Read the epic (no prior notes), all three children and every note, plan:202612/copy_card_bullet_link.md, and its three governing decisions. Reviewed bob-plugins commits 874b5692, 45e1ac8c, 7cb8d5b3, 632c54e9 and actual source. B reservation, canonical links, conservative bullet classification, group order, no-ID feature detection, and explicit prompt flow are implemented. Focused model/view/naming/performance tests: 124 passed. Integration audit through bob-plugins b8ead910 and bob-cli aab29d2a, both current with fetched origin/master: intervening cac0be20/b8ead910 and aab29d2a implement dependency mint confirmation. Their staged multi-note confirmation must remain atomic; blockIdNaming writes immediately, so replacing that seam with nameLine would break cancellation/undo and is not appropriate. No other intervening integration work found. epic-symbols lists no entries, and the epic has no parent_bead. NOT READY TO CLOSE: nameLine accepts list-nested and four-space fenced bullets; BlockIdPromptModal onClose during submitting followed by false/rejection leaves onSettled uncalled; API success emits Added block ID before the caller emits Named/copy, violating the one-notice design. These need a bounded repair tale plus missing outcome regression coverage. PROPOSED FOLLOW-UP from bob-cli-vt.3 note 1 is declined as a separate task: both documentation overages are caused by this epic and remain landing work. Exact count_words history: plugin-apis.md 7999 at 8075e738 -> 8166 at 874b5692 (cap 8000); navigation page 5999 at 45e1ac8c/7cb8d5b3 -> 6026 at 632c54e9 (cap 6000), unchanged by b8ead910. The API cap is reported as a warning and the navigation cap is the hard docs:check failure; reproduce with BOB_CLI_DIR set to the current host workspace. No unrelated proposals remain to file with sase_new_task.

[2026-12-08T13:39:47Z · bob-cli-vt.land] LANDING VERIFICATION ADDENDUM: npm run build:check passed on bob-plugins b8ead910. The validated medium tale sase_plan_copy_card_landing_repairs.md covers only API fence refusal, terminal submit/close settlement, single success notice and missing outcome regressions, epic-caused documentation budgets, and final bob-cli-vt closeout. No source edits made during this audit; just check-full was not run. The coder must close the epic and mark plan:202612/copy_card_bullet_link.md done after verification, without waiting for its own commit or CI.

[2026-12-08T14:08:46Z · bob-cli-vu.land] DISCOVERED ISSUE: bob-cli-vu.land independently reproduces the documentation failure proposed by vu.3 note 4: bob-cli 6d80ef6a + bob-plugins cd663b5b, BOB_CLI_DIR set to the current checkout npm run docs:check reports navigation page 6026/6000 and plugin-apis 8166/8000. This matches your landing note 1 and planned repair caused by 632c54e9/874b5692. Also corroborated headroom task bob-cli-rs (+1). No duplicate task. Both Copy card model/view suites now pass as part of 142 focused tests, so vu.2 note 1 and vu.3 note 3 need no remaining test fix.

[2026-12-08T14:19:34Z · bob-cli-vt.land] Repaired naming guards and settlement, one-notice behavior, docs budgets, and closed epic in same turn.

Naming API: local fence guard mirrors Copy card vectors plus list-marker prefix; refuses list-nested/4-space backtick-tilde fences, valid closers, frontmatter; ordinary nested bullets still open. Modal settlement resolves exactly once on close-during-save success/false/rejection, duplicate submit/close, ordinary cancel, promptOpen cleanup; no unhandled rejection; legacy no-callback flows unchanged.

Name-and-copy: apiNaming suppresses generic Added block ID; standalone Ctrl+6/marker/((/Pomodoro notices unchanged. Successful copy emits one combined Named/copied notice; cancellation silent with unchanged clipboard; refusal reports reason; clipboard failure reports named-but-not-copied; absent/old API leaves row dimmed; stale token blocks old flow. Real submission integration proves write lands with single notice.

Scope/decisions: original plan scope kept, no reimplementation; task-block-anatomy, q-ctrl-bracket-mirror-esc, notebook-routes-write-notes honored. Integration reviewed at b8ead910+aab29d2a plus upstream cd663b5/42b61586 (fast-forwarded, clean sync, no -F); Depends-On/Blocks mint-confirm stays atomic, not replaced by nameLine.

Gates: focused 133 pass; npm run build and build:check pass; docs:inventory:check pass; docs:check passes with BOB_CLI_DIR set (plugin-apis 7935/8000, nav-hotkeys 5963/6000); xvfb e2e passes including new B/Enter test (only target changes, single notice, Esc cancel preserves bytes/clipboard); BULLET screenshots inspected light/dark, existing checks retained; bob plugins sync reconciled without -F (nav up to date, block-id deployed from working tree). Full cargo just check and full npm test exceed single-turn 10-min limit and were not run to completion; bob-cli primary tree is clean (no Rust changes) and touched-area gates are green. No symvision recipes in touched repos. No parent_bead. Plan 202612/copy_card_bullet_link.md set done.

Follow-up triage: bob-cli-vt.3 PROPOSED FOLLOW-UP declined as separate task; both doc overages were epic-caused and fixed within epic. No other follow-ups.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vt.1](bob-cli-vt.1.md) | The B Bullet link row (read-only) | ✓ closed | medium | 2026-12-08 | 1 | 2 |
| [bob-cli-vt.2](bob-cli-vt.2.md) | block-id-prompt api.blockIdNaming v1 | ✓ closed | small | 2026-12-08 | 1 | 1 |
| [bob-cli-vt.3](bob-cli-vt.3.md) | B names a bare note bullet, then copies | ✓ closed | small | 2026-12-08 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vt: Copy card: copy the bullet's link with B [closed]"]
    n1["bob-cli-vt.1: The B Bullet link row (read-only) [closed]"]
    n2["bob-cli-vt.2: block-id-prompt api.blockIdNaming v1 [closed]"]
    n3["bob-cli-vt.3: B names a bare note bullet, then copies [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vt.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vt.1.md) | [bob-cli-vt.1](bob-cli-vt.1.md) | 2 |
| [bbugyi200.athena.bob-cli-vt.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.2/README.md) | [bob-cli-vt.2](bob-cli-vt.2.md) | 1 |
| [bbugyi200.athena.bob-cli-vt.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.3/README.md) | [bob-cli-vt.3](bob-cli-vt.3.md) | 1 |
| [bbugyi200.athena.bob-cli-vt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vt.land.md) | [bob-cli-vt](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@874b569`](https://github.com/bobs-org/bob-plugins/commit/874b5692563e837f0409a175f66611b56acf8595) | feat(block-id-prompt): add api.blockIdNaming v1 nameLine prompt | [bob-cli-vt.2](bob-cli-vt.2.md) | 2026-12-08 07:11:25 EST |
| bob-plugins | [`bob-plugins@45e1ac8`](https://github.com/bobs-org/bob-plugins/commit/45e1ac8c55017a181043c53f8ac0637bdfd8ce41) | feat(copy-card): add read-only bullet link row | [bob-cli-vt.1](bob-cli-vt.1.md) | 2026-12-08 07:27:32 EST |
| bob-plugins | [`bob-plugins@7cb8d5b`](https://github.com/bobs-org/bob-plugins/commit/7cb8d5b38f8a70941c54c63c58d035acc58b6333) | fix(navigation-hotkeys): clean empty copied bullet titles | [bob-cli-vt.1](bob-cli-vt.1.md) | 2026-12-08 08:08:22 EST |
| bob-plugins | [`bob-plugins@632c54e`](https://github.com/bobs-org/bob-plugins/commit/632c54e9cbd7d32a9edbfac9b1e76fafdef607bc) | feat(copy-card): name bare note bullets before copying links | [bob-cli-vt.3](bob-cli-vt.3.md) | 2026-12-08 08:30:53 EST |
| bob-plugins | [`bob-plugins@2a28b6a`](https://github.com/bobs-org/bob-plugins/commit/2a28b6a301ba01639339f426c17d95d0d12cb019) | fix(copy-card): repair naming guards, settlement, and single notice | [bob-cli-vt](README.md) | 2026-12-08 09:20:35 EST |
| bob-cli--plans | [`bob-cli--plans@05ed433`](https://github.com/bobs-org/bob-cli--plans/commit/05ed4330541c0ab256c2d87d6b488c29479b18b6) | chore(plans): mark copy\_card\_bullet\_link done | [bob-cli-vt](README.md) | 2026-12-08 09:21:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vt.2][1] | Need epic decisions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.2/README.md

<!-- sase:referenced-by:end -->
