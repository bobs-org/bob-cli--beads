# Bead: bob-cli-4t — Record the accepted inbox answer-routing contract

[Bead Pages](../README.md) / bob-cli-4t

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-4q.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4q.land.md) · **Size:** small
**Created:** 2026-10-06 15:54:10 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-4n][1] | adjacent glossary containment work, separate from the inbox answer-routing decision |
| related | [bead:bob-cli-6c][2] | Also edits glossary/area-note.md residence wording |
| related | [bead:bob-cli-br][3] | Related inbox routing design records; 4t owns Obsidian gesture behavior, br owns capture atomic batch and thin-client ownership |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4n/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6c/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-br/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-4q.4 note #1, required by the approved epic's docs-and-rollout step 6. The delivered feature (bob-plugins bff5585/73cd4b0/3689d34; bob-cli docs ade4b8a) is documented, but the decisions roster has no inbox-routing record and glossary:area-note still mentions only Ctrl+Shift+M for task filing. Add an immutable decisions/inbox-answers-route-first.md strand recording the approved inbox contract: on an open task in inbox.md or a direct area child, non-closing Ctrl+Shift+P commits and cursor-task Ctrl+Shift+Enter prompt last, act then move, never follow, and advance as answers only when moved. Ctrl+Shift+M keeps following and parking. Record the rejected alternatives and reasons from plan:202610/inbox_routing.md (route first, move first, write before prompt, rebuilding an in-card stage, per-key config); explain the stay escape hatch and close exclusions. Add one sentence to glossary/area-note.md about these inbox-routing gestures. Follow decisions-web conventions; do not rewrite accepted records. Obtain required memory approval and run sase memory init when implemented. This task records the accepted design; it must not redesign the feature or alter sticky lanes. bob-cli-4n is adjacent glossary containment work, not a duplicate.

---

\## Memory update

- **Path:** `decisions/inbox-answers-route-first.md`

Add an immutable decisions/inbox-answers-route-first.md strand recording the approved inbox contract: on an open task in inbox.md or a direct area child, non-closing Ctrl+Shift+P commits and cursor-task Ctrl+Shift+Enter prompt last, act then move, never follow, and advance as answers only when moved. Ctrl+Shift+M keeps following and parking. Record the rejected alternatives and reasons from plan:202610/inbox_routing.md (route first, move first, write before prompt, rebuilding an in-card stage, per-key config); explain the stay escape hatch and close exclusions. Add one sentence to glossary/area-note.md about these inbox-routing gestures. Follow decisions-web conventions; do not rewrite accepted records. Obtain required memory approval and run sase memory init when implemented.

## Notes

[2026-10-06T19:57:00Z · bob-cli-4q.land] RELATED: bob-cli-4n is adjacent glossary containment work (Reference Note phrasing), not this new inbox answer-routing decision plus Area Note sentence. Typed artifact related link was rejected by the pre-existing event-store corruption tracked by bob-cli-21; relation retained here.

[2026-10-06T20:19:56Z · 0xi] COORDINATION: glossary:inbox-file (Inbox File, alias inbox note) now defines inbox.md plus its direct area children and already summarizes the Ctrl+Shift+P / Ctrl+Shift+Enter inbox-routing gestures. When this bead is implemented, prefer linking [[decisions/inbox-answers-route-first]] from glossary/inbox-file.md and turning Area Note's 'the inboxes (inbox, mac_inbox, gkeep_inbox)' phrase into an [[inbox-file]] link, rather than adding a separate gesture sentence to glossary/area-note.md that would duplicate the new strand. This bead's description names only area-note and the decision strand, so confirm the inbox-file edit with Bryan per /sase_memory_write before making it.

[2026-10-31T14:31:33Z · bn--code] The pending inbox-answers-route-first record must now also cover Alt+N (plan:202610/alt_n_inbox_route_and_walk_advance.md, implemented in bob-navigation-hotkeys 2.63.0): on an open inbox task Alt+N prompts after the status-probe refusals and, for a Pending release, after the Work Log prompt, then the route picker; Enter acts then moves and settles the route outcome, Shift+Enter stays, Esc cancels with nothing written; Alt+N on a Task Link line never routes. Do not write the record in the Alt+N tale; it stays open here.

[2026-11-17T16:10:37Z · 1dh] 2026-11-17 triage (re-scope): the glossary half is effectively done (glossary:inbox-file describes the routing gestures). Only the decision record remains.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4t: Record the accepted inbox answer-routing contract [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bn--code][1] | Need the pending inbox-routing bead before corroborating Alt+N coverage | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.0e.cdx][3] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][4] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bn.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->
