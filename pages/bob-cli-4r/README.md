# Bead: bob-cli-4r — Highlights sync renders the page-1 marker mirror as an annotation when the sidecar has a setext title preamble

[Bead Pages](../README.md) / bob-cli-4r

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.3s.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3s.cld/README.md) · **Size:** large
**Created:** 2026-10-06 15:06:51 EDT · **Closed:** 2026-10-24 09:28:12 EDT

## Previously Closed

> ↺ Closed 2026-10-07T01:38:24Z · done
>
> (none)
>
> Reopened 2026-10-15T13:23:04Z by a +1 from @7s

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bf][1] | Same color-grouped sidecar shape and live note (remote_sase_agents_consolidated); 4r fixed its title-prefixed marker mirror |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bf/README.md

<!-- sase:links:end -->

## Description

Found while researching a `bob highlights` -> `bob ref` read surface (agents reading Bryan's annotations).

Highlights' current Markdown sidecar export starts with a setext title preamble before the first page heading, e.g. `lib/blogs/steve_kinney_agent_memory.md`:

\```
Memory Systems for AI Agents: ... | Steve Kinney
================================================

\#### [Page 1](highlights://steve_kinney_agent_memory#page=1)

\##### 2026-06-03:

- status: wip
- parent: memory_ref
- url: https://stevekinney.com/writing/agent-memory-systems

***
\```

The generated region of `ref/blogs/steve_kinney_agent_memory.md` then renders the page-1 PDF marker as if it were one of Bryan's annotations:

\```
\### Page 1

> [!note] - status: wip
> - parent: memory_ref
> - url: https://stevekinney.com/writing/agent-memory-systems

^h-a135b63accaf
\```

Repro (read-only, on athena's vault):

\```
cd ~/bob
rg -l -U '\[!note\] [-*] status: \w+\n> [-*] parent:' ref | wc -l      # 113
rg -l '^highlights_count: [1-9]' ref | wc -l                           # 115
\```

All 113 affected notes have a sidecar whose line 2 is a setext `===` underline; of the 2 unaffected annotated notes, one has no setext preamble. Likely root cause (not yet confirmed by a unit test): `render_sidecar_highlights` / `annotation_tasks` skip only the *first* annotation for which `is_sidecar_marker_mirror` is true (`skipped_marker_note` one-shot in `src/native/highlights_ref/sidecar_render.rs` ~L30 and `annotation_tasks.rs` ~L18), and every `StandaloneNote` qualifies. The setext title (and author line with a `---` underline, which is also a spacer) appears to parse as a standalone-note chunk that consumes the one-shot skip, so the real marker list becomes the second standalone note and renders. Fixture `tests/fixtures/highlights_ref/linked_sidecar.md` has no setext preamble, so tests do not cover this shape.

Note the leaked mirror is the marker as Highlights last exported it, so it is often stale (`status: wip` / `ready` on notes whose real status is `read`).

---

\## Bug

- **Location:** `src/native/highlights_ref/sidecar_render.rs (is_sidecar_marker_mirror, skipped_marker_note) + src/native/highlights_ref/sidecar.rs (parse_sidecar_markdown)`

Found while researching a `bob highlights` -> `bob ref` read surface (agents reading Bryan's annotations).

Highlights' current Markdown sidecar export starts with a setext title preamble before the first page heading, e.g. `lib/blogs/steve_kinney_agent_memory.md`:

\```
Memory Systems for AI Agents: ... | Steve Kinney
================================================

\#### [Page 1](highlights://steve_kinney_agent_memory#page=1)

\##### 2026-06-03:

- status: wip
- parent: memory_ref
- url: https://stevekinney.com/writing/agent-memory-systems

***
\```

The generated region of `ref/blogs/steve_kinney_agent_memory.md` then renders the page-1 PDF marker as if it were one of Bryan's annotations:

\```
\### Page 1

> [!note] - status: wip
> - parent: memory_ref
> - url: https://stevekinney.com/writing/agent-memory-systems

^h-a135b63accaf
\```

Repro (read-only, on athena's vault):

\```
cd ~/bob
rg -l -U '\[!note\] [-*] status: \w+\n> [-*] parent:' ref | wc -l      # 113
rg -l '^highlights_count: [1-9]' ref | wc -l                           # 115
\```

All 113 affected notes have a sidecar whose line 2 is a setext `===` underline; of the 2 unaffected annotated notes, one has no setext preamble. Likely root cause (not yet confirmed by a unit test): `render_sidecar_highlights` / `annotation_tasks` skip only the *first* annotation for which `is_sidecar_marker_mirror` is true (`skipped_marker_note` one-shot in `src/native/highlights_ref/sidecar_render.rs` ~L30 and `annotation_tasks.rs` ~L18), and every `StandaloneNote` qualifies. The setext title (and author line with a `---` underline, which is also a spacer) appears to parse as a standalone-note chunk that consumes the one-shot skip, so the real marker list becomes the second standalone note and renders. Fixture `tests/fixtures/highlights_ref/linked_sidecar.md` has no setext preamble, so tests do not cover this shape.

Note the leaked mirror is the marker as Highlights last exported it, so it is often stale (`status: wip` / `ready` on notes whose real status is `read`).


113 of 115 annotated reference notes show a fake, often stale "status/parent" note as an annotation; `highlights_count` is inflated by one for each; any agent or command that reads annotations (the planned `bob ref show` / annotation export) would surface it as Bryan's own note. The fix also needs a decision on vault churn: removing the block would tombstone `^h-...` IDs under "Removed highlights" in ~113 notes unless the mirror block is dropped silently.

## Notes

[2026-10-07T01:38:24Z · bob-cli-4w.8] Resolved by phase bob-cli-4w.8 (sync-fixes): content-based marker-mirror detection via region::is_marker_mirror_text, sidecar preamble skip, silent drop of leaked blocks without tombstones, and close-date stamping. Verified by new unit tests (setext_preamble_*, leaked_mirror_and_preamble_blocks_drop_silently_*) and CLI tests (highlights_ref_sync_drops_leaked_mirror_without_tombstone, close/cancel date stamping). Full CLI suite 1047/1047 green.

[2026-10-24T12:39:40Z · bob-cli-an.6.6.6.5.2] Color-grouped variant fixed on phase bob-cli-an.6.6.6.5.2 (see phase note for full evidence). Live read-only with fresh 08:39 EDT 2026-10-24 binary: remote_sase_agents_consolidated library-API 1 annotation/1 comment, excluded.marker_mirrors 1 (phantom h-0803707b4f20 excluded, genuine h-e2d9e4fa6422 survives; stored highlights_count still 2); apollo_remote_agents_workspace_topology 0/0, excluded 1 (phantom h-d003d0a4b3ab excluded; stored highlights_count still 1). Census list -R all -n 10000: 1,122 listed, 86 positive stored; show of all 86: 2 excluded total, 0 unexcluded mirror-like. Isolated-vault regressions prove phantom removal without tombstone and genuine ID stability. Leaving open for the parent epic lander; no live sync performed.

[2026-10-24T13:28:12Z · bob-cli-an.6.6.6.5.land] Verified by lander bob-cli-an.6.6.6.5 (2026-10-24). Phase bob-cli-an.6.6.6.5.2 (bff7bc72) teaches region::is_marker_mirror_text to strip a color-grouped setext title prefix (raw two-line or rendered one-line) and require the remainder to be a status/parent marker. Live sidecar parse with current master: the lib/chat/remote_sase_agents_consolidated.md chunk is StandaloneNote mirror=true, and the region block h-0803707b4f20 is mirror=true. Live read-only bob ref sync --dry-run with a fresh build (CARGO_TARGET_DIR binary; the workspace target/debug/bob is stale from Oct 18): remote_sase_agents_consolidated note_action=update highlights_count 2->1, apollo_remote_agents_workspace_topology note_action=update 1->0. Real sync on a scratch copy of both notes drops the phantom blocks with no 'Removed highlights' tombstone, keeps genuine h-e2d9e4fa6422, and a second dry-run is note_action=none. Page-marker leak recount: rg '[!note] - status:...parent:' over ref/ = 0 of 86 annotated notes. The only remaining leaks are those two color-grouped notes, which the next scan/sync with a released build cleans. No live vault write. Focused highlights tests and just check pass apart from bob-cli-bd's two continuation tests (see the epic close note).

## +1 Evidence

> **+1** by `7s` · 2026-10-15 09:23:04 EDT
> **Observed since:** 2026-10-15 09:23:04 EDT
>
> Variant the 4r fix missed: Highlights sidecars grouped by COLOR rather than by page. They have no page heading at all, so no preamble is recognized.
>
> Repro (2026-10-15, installed bob and current master ba71710, both after the close):
> `bob ref show ref/chat/remote_sase_agents_consolidated.md -f json` still returns a `kind: note` annotation, `page_label: null`, block h-0803707b4f20, with comment:
> "「remote_sase_agents_consolidated」 =================================\n\n- status: wip\n- parent: sase_ref\n- agent: research.final-11"
> `ref/chat/apollo_remote_agents_workspace_topology.md` has the same shape. Both notes were re-synced on 2026-10-07 06:30 (vault commit f775fd7a, the post-fix sweep), and the block survived it.
>
> Sidecar head (`lib/chat/remote_sase_agents_consolidated.md`): the `「…」` setext title + `===` underline, then `#### Yellow` (a color heading, not a page heading), `##### 2026-06-06:`, the marker list, then `***`. Every highlight in these exports has `page_label: null`.
>
> Root cause (from reading the code): the title line is glued onto the marker chunk. `region::is_marker_mirror_text` -> `marker::parse_marker` rejects line 1 ("expected '- key: value'"), so the mirror check returns false. Neither the preamble skip (it needs a page heading) nor the silent-drop path catches it.
>
> Impact: the stale marker shows as Bryan's own standalone note in `bob ref show` (all formats), in the Mac Copy card's A/H output, and in `annotation_count`/`comment_count`. Found while planning the Bob Refs inspector highlights section (it deliberately keeps standalone notes out of the inspector).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4r: Highlights sync renders the page-1 marker mirror as an annotation when the sidecar has a setext title preamble [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-4w.8][1] | Need leaked mirror background | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.land][2] | Lander of bob-cli-an.6.6.6.5 rechecking evidence before closing this task | 2 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 3 |
| read-by | [agent:research.0e.cdx][4] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][5] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.grk][6] | Need compact status of the ten highest-impact candidates before ranking | 1 |
| read-by | [agent:research.3s.final][7] | Verify status of beads cited by bob ref research reports (marker leak, JSON flag, noun policy, clip dedupe) | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4w.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.grk/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3s.final/README.md

<!-- sase:referenced-by:end -->
