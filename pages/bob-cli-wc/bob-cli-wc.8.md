# Bead: bob-cli-wc.8 — Finish bob-cli-wc - Record Link index and Links cabinet fixes, record\_ref contract fixes, and Mac record capture fixes

[Bead Pages](../README.md) / [bob-cli-wc](README.md) / bob-cli-wc.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Assignee:** `bob-cli-wc.8.land`
**Created:** 2026-12-09 19:32:12 EST · **Closed:** 2026-12-10 14:26:02 EST
**Plan:** [202612/record\_links\_landing\_fixes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_landing_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/record_links_landing_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_landing_fixes.md

<!-- sase:links:end -->

## Description

Record cards count every same-album link correctly, with #hide children hidden, frontmatter links included, and no Obsidian hang or vault-wide repaint, and the Links cabinet looks and reads the way bob-cli-wc specified. In Bob Mac Capture, Return submits after a +stem ref, a comma restores only where it should, and an older app still decodes new-bob record_ref rows.

## Notes

[2026-12-10T05:50:56Z · bob-cli-wc.8.land] LANDING TRIAGE (bob-cli-wc.8.land): PROPOSED FOLLOW-UP outcomes. (1) bob-cli-wc.8.1 #1 search-smoke '%l @route': DECLINED, no longer reproduces; bob-plugins scripts/docs-check.sh against bob-cli 7b19081e passes search smoke (143 cases) and every other gate. (2) bob-cli-wc.8.1 #2 live newestDate null: EPIC-CAUSED, kept as remaining epic work; recordLinkIndexMentionDateFromCache reads listItems[].original, which real ListItemCache lacks, and recordLinkIndexMentionStamp has no runtime caller, so dates never render and snippet choice falls back. (3) bob-cli-wc.8.3 #1 books/maintenance.rs E0061/E0425: DECLINED, already fixed on origin (4a8c0cad) before landing; HEAD builds. (4) bob-cli-wc.8.4 #1 bob-cli-s2 word budget: DUPLICATE of open bob-cli-s2; just docs-check now passes at 7b19081e, recorded as a note on bob-cli-s2. (5) bob-cli-wc.8.4 #2 comma rewrite returns parent_task: EPIC-CAUSED (bob-cli-wc grammar 45), kept as remaining epic work; reproduced: bob capture-rewrite on '@eat/30_burger\n- note ,' returns alias.id parent_task because capture_rewrite.rs loads no record policy for the comma, while capture-complete at the same caret returns record_ref.

[2026-12-10T08:53:40Z · bob-cli-wc.8.5.land] CHILD LANDING BLOCKER: bob-cli-wc.8.5 verification found a recorded +64.7% comma-rewrite p95 regression against the 20% guard, lost first-level dates on a nested mention after a sibling bullet (reproduced against generated plugin), and a Mac empty-list restore test that uses a mismatched +zzzz response and never waits for completion to settle. The child stays open; a medium repair tale will finish these and then recheck this parent and bob-cli-wc for normal nested closeout. Current guarded plugin deployment also needs reconciliation with the later landed chapter changes. No force close.

[2026-12-10T19:26:02Z · bob-cli-wc.8.5.land] NESTED CLOSEOUT (bob-cli-wc.8.5.land rerun). Rechecked: phases wc.8.1-.4 closed; child epic wc.8.5 closed after its repairs (comma-rewrite record policy + perf within the 20% gate, live Record Link dates/snippets/jumps and nested-stamp ownership, record-note [[/(( completion restored in bob 46bcbf76, Mac fixtures regenerated and record tests repaired). Landing note #1 outcomes stand: (1) search-smoke declined (no repro), (3) books build errors declined (fixed on origin 4a8c0cad), (4) recorded on bob-cli-s2, and (2) live newestDate plus (5) comma parent_task were delivered by wc.8.5.2 and wc.8.5.1. Note #2's blocker is resolved by the wc.8.5 close. Plan acceptance: #hide/frontmatter counts and the no-rescan index (8.1), the Links cabinet spec (8.2 + 8.5.2), Return after +stem (8.3/8.4 + 8.5.3), the old-app record_ref decoder and verbatim copy (8.4 + 8.5.3). Delivery: all 12 plugins synced at bob-plugins 140fe104; bob-cli ubuntu CI test green at b6d4d437; Mac macos-ci-check snapshot 6b313e2e run 48620740592 passed Lint/Build/Test/Bundle/Verify/Launch/Install; no Cargo.toml/CHANGELOG edits. Post-child drift: bob-cli through e567457e and Mac through 21a9d9b1 (route scopes, type accelerators, books) don't touch record_ref/Record Link code. No epic-symbol entries; bob-cli has no symvision recipe. Pending, plan-permitted: the live Obsidian pass and the Mac latency/e2e pass.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.land.md) | [bob-cli-wc.8](bob-cli-wc.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land--2][1] | Reread parent landing bead before nested closeout | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][1] | Review parent epic scope, descendant state, notes, and linked plan readiness | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
