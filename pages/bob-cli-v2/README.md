# Bead: bob-cli-v2 — bob albums update tracks.rewrites lists every page of a nested Choices field for any edit

[Bead Pages](../README.md) / bob-cli-v2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.85.cld` · **Size:** medium
**Created:** 2026-12-06 13:54:38 EST · **Closed:** 2026-12-06 15:48:10 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-uj][1] | The subtracks epic (outline_updates phase) introduced the tracks consequence whose rewrites over-report |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uj/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/albums/update/ops.rs:2979 tracks_for_field (rewrite_keys seeded via ring_and_ancestors for every key)`

Dry runs against the live vault with bob 0.7.0 (nothing written):

1. `choice.set {description: "Prompts as a language."}` on `sase_blog_zettel` field `section`, value `macros` (a leaf subtrack under `what`):
   `bob albums update sase_blog_zettel -d -f json -i env.json` -> `tracks[0]`: choices 0, moves 0, **rewrites 15** (every page in the field, including unrelated roots such as intro/close/future).
2. Outline-neutral `choice.move {value: "tui", position: 9}` (declared 5->9; pre-order unchanged): consequence `move choice "tui" on "section" 5→9`, `tracks[0].rewrites` lists intro, close, future, how_i_use_sase, not_ready, tui, what, and every what/* page.
3. Control: a label edit on the flat `status` field returns no `tracks` consequence.

Root cause: `tracks_for_field` (src/native/albums/update/ops.rs:2979-3096) loops over **every** choice key and inserts `ring_and_ancestors(before)` and `ring_and_ancestors(after)` for each key unconditionally, so on any nested field the rewrite set is the whole field. Only the `before_crumb != after_crumb || before_path != after_path` check is per-key.

Fix direction: seed `rewrite_keys` only from keys whose breadcrumb, path, label, sibling position, or own projected content changed, then add those keys' rings/ancestors; or compute `rewrites` as the plan defined it ("the other track pages whose bytes change") by diffing planned page bytes before/after. Tests: description-only `choice.set` on a nested leaf reports at most the pages that embed it; outline-neutral `choice.move` reports no rewrites.


The album card editor (bob-ledger-tools 241yh `albumChoiceTracksPreviewText`) paints `N pages rewritten` from this field in its status rule for every edit on a nested field, so an ordinary description edit on a SASE blog section previews "15 pages rewritten". Previews that over-report train Bryan to ignore the loud consequence that structural (reparent) edits rely on. JSON value fix only; no contract change.

## Notes

[2026-12-06T20:48:10Z · bob-cli-v5.1] Fixed by phase bob-cli-v5.1 (uncommitted phase work; commit lands with the phase): tracks_for_field in src/native/albums/update/ops.rs now derives per-page schema signatures instead of seeding ring_and_ancestors for every key, so the nested-leaf description edit reports 2 rewrites, not 15. Verified: 10-track cross-check tests green, live dry run on scratch vault shows exactly [what.md, what/macros.md], walk C1 unit tests green.

## References

- research:202612/subtrack\_authoring\_in\_album\_editor\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v2: bob albums update tracks.rewrites lists every page of a nested Choices field for any edit [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.1][1] | Check open bug bead to close | 1 |
| read-by | [agent:research.85.cld][2] | Verify new bug bead status after update | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.85.cld/README.md

<!-- sase:referenced-by:end -->
