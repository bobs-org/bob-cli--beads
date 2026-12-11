# Bead: bob-cli-x0 — Bob Refs ⌘P project/area scope filter (^cmd-p-ref-key)

[Bead Pages](../README.md) / bob-cli-x0

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8y.plan.md) · **Assignee:** `bob-cli-x0.land`
**Created:** 2026-12-11 08:07:56 EST · **Closed:** 2026-12-11 13:18:26 EST
**Plan:** [202612/refs\_cmd\_p\_scope\_filter.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_cmd_p_scope_filter.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/refs_cmd_p_scope_filter.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-x5][2] | The ⌘P scope filter epic that built the picker this task extends |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_cmd_p_scope_filter.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-x5/README.md

<!-- sase:links:end -->

## Description

In Bob Refs, ⌘P opens a searchable picker that scopes the reference list to one project, area, or legacy ref collection, including everything filed beneath it, and a bare Return on the preselected "All" row clears an active scope. bob computes every ref's ancestry; the Mac app only filters what bob returned.

## Notes

[2026-12-11T17:14:18Z · bryanbugyi34@gmail.com] There is currently a problem running 'just install' for the bob-mac-capture app that I think this epic caused. See 🔒 bob\_mac\_capture\_error.txt for context. The epic lander agent should fix this before landing.

[2026-12-11T17:58:12Z · bob-cli-x0.land] LAND TRIAGE (bob-cli-x0.land): PROPOSED FOLLOW-UPs. (1) x0.1 #2, three book-birth tests asserting the pre-e567457e born ^prj line: re-confirmed failing on a6805039 (lib missing_books_note_births_a_project_and_is_byte_stable; tests/cli progress_moves_state_and_the_current_chapter and v2_two_births_share_one_parent_and_settle). Caused by e567457e (bob-cli-wa, closed), not this epic. Filed as bob-cli-x3 (task ci, small), linked to bob-cli-wa. (2) x0.3 #1, a decisions-web record for scope membership: DECLINED. The reviewer chose memory_scope_decision_record = no, and filing a task would override that decision. (3) x0.3 #2, preselect the selected ref's home in the unfiltered ⌘P picker: filed as bob-cli-x5 (task feature, medium). Plan P2 deferred it, and it changes reviewed A4 behavior. (4) x0.3 #3, docs at the word cap: the keyboard.md part duplicates bob-cli-wt, so I recorded a +1 there; refs.md had no task, so I filed bob-cli-x4 (task feature, small). Both pages were already at the cap before the epic (raw wc: refs 6020 to 6019, keyboard 6041 to 6043), so this is not epic-caused. The plan's other 'Follow-ups (outside this epic)' ideas (inspector parent chip, @route alias, MRU order, --under) were never proposed by a phase and stay unfiled to avoid a wish list.

[2026-12-11T18:18:26Z · bob-cli-x0.land] LAND VERIFIED (bob-cli-x0.land). Phases x0.1, x0.2, and x0.3 are closed with notes addressed. bob-cli: df172ded and 7c59e5dd add the additive parent_chain (route/kind/closed) after parent on list/find/show. The walk starts at the frontmatter parent through HomeResolver, closed means ProjectStatus terminal, and -P stays direct-parent. The 13 parent_chain lib tests pass. A workspace bob build against the live vault emits [parent, parent_chain, task] order, sase_blog -> [sase_blog, sase, dev], sase_ref -> [sase, dev], obsidian_ref -> [], and sase hybrid membership 264 (259 at plan time). a6805039 updated glossary:ref-panel, the only memory edit the reviewer allowed; no decisions record was added, per memory_scope_decision_record = no. bob-mac-capture: 442fb6a0 (RefsCore) adds RefParentChainEntry decodeIfPresent/round-trip, the RefsScopeFilter hybrid ASCII-folded predicate at the RefsRanker/RefsTabsRanker kind seam (collision and unmatched tabs only under .all), and the picker (All pinned, projects open-before-closed then areas then collections, book_<id> omitted, .md dedupe, A4 commit outcomes, revalidate). 06387930 (panel) adds the ⌘P router (Caps Lock ignored, IME passthrough, Ctrl-P unchanged), the card, the token and Backspace peel, the older-bob banner, and docs; its exact-SHA CI 48830209682 passed. These honor the hybrid/full/closed=yes decisions. Integration: since the epic started, bob-cli master has only epic commits, bob-plugins has only a71680b5 (record-links, unrelated), and bob-mac-capture has only bob-cli-x2.2 commits (signed record leads, unrelated to refs); nothing needed to adopt parent_chain or duplicated it. The epic's 'just install' note: the Mac build failure in RecordNotePreviewView.swift came from 25def3e7 (bob-cli-x2.2), not this epic; 0602b3e6 still failed on .foregroundColor(.tertiary), and x2.2's own agent fixed it in b2e9b35e, whose master CI run 48838342895 passed every step including Build, Test, Bundle, Launch smoke, and Install and reinstall. I made no edit to avoid racing that agent. Follow-ups: bob-cli-x3 (ci), bob-cli-x4 and bob-cli-x5 (feature), a +1 on bob-cli-wt, and the decisions record declined (see the triage note). epic-symbols: none.

## Attachments

- 🔒 bob\_mac\_capture\_error.txt · text/plain · 4.37207 KiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-x0.1](bob-cli-x0.1.md) | bob ref rows emit parent\_chain (bob-cli) | ✓ closed | small | 2026-12-11 | 1 | 2 |
| [bob-cli-x0.2](bob-cli-x0.2.md) | RefsCore scope filter, ranker seam, and picker state (bob-mac-capture) | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [bob-cli-x0.3](bob-cli-x0.3.md) | ⌘P picker card, scope token, and panel lifecycle (bob-mac-capture) | ✓ closed | medium | 2026-12-11 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x0: Bob Refs ⌘P project/area scope filter (^cmd-p-ref-key) [closed]"]
    n1["bob-cli-x0.1: bob ref rows emit parent_chain (bob-cli) [closed]"]
    n2["bob-cli-x0.2: RefsCore scope filter, ranker seam, and picker state (bob-mac-capture) [closed]"]
    n3["bob-cli-x0.3: ⌘P picker card, scope token, and panel lifecycle (bob-mac-capture) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.1/README.md) | [bob-cli-x0.1](bob-cli-x0.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-x0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x0.2.md) | [bob-cli-x0.2](bob-cli-x0.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-x0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x0.3.md) | [bob-cli-x0.3](bob-cli-x0.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-x0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.land/README.md) | [bob-cli-x0](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`df172de`](https://github.com/bobs-org/bob-cli/commit/df172ded7bd9fc60deafd7e86c5f83e2e88f5a2f) | feat(ref): emit parent ancestry on library rows | [bob-cli-x0.1](bob-cli-x0.1.md) | 2026-12-11 08:27:48 EST |
| bob-mac-capture | [`bob-mac-capture@442fb6a`](https://github.com/bobs-org/bob-mac-capture/commit/442fb6a01d733e631a1bbf5c9b6f6a94f0b62438) | feat(refs): add project scoped filtering | [bob-cli-x0.2](bob-cli-x0.2.md) | 2026-12-11 08:45:12 EST |
| bob-cli | [`7c59e5d`](https://github.com/bobs-org/bob-cli/commit/7c59e5dde2fb4c371d3451db3c6410ead72b6803) | feat(ref): walk parent\_chain from the frontmatter parent | [bob-cli-x0.1](bob-cli-x0.1.md) | 2026-12-11 09:34:34 EST |
| bob-cli | [`a680503`](https://github.com/bobs-org/bob-cli/commit/a6805039e7c86279706cbdb2f8096fc9759ed273) | docs(memory): name the ⌘P scope filter in glossary:ref-panel | [bob-cli-x0.3](bob-cli-x0.3.md) | 2026-12-11 11:53:35 EST |
| bob-mac-capture | [`bob-mac-capture@0638793`](https://github.com/bobs-org/bob-mac-capture/commit/063879300a7ac14e21087dd0c6ba1c87a27b4011) | feat(refs): add the ⌘P scope filter card, token, and panel lifecycle | [bob-cli-x0.3](bob-cli-x0.3.md) | 2026-12-11 11:54:08 EST |
| bob-cli--plans | [`bob-cli--plans@c325ad4`](https://github.com/bobs-org/bob-cli--plans/commit/c325ad448585392bf77a9c954b854731535ba076) | chore(plans): mark refs\_cmd\_p\_scope\_filter done after bob-cli-x0 lands | [bob-cli-x0](README.md) | 2026-12-11 13:19:22 EST |
