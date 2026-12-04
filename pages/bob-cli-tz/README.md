# Bead: bob-cli-tz — Album tracks: read one slice of an album as one beautiful page

[Bead Pages](../README.md) / bob-cli-tz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.land`
**Created:** 2026-12-03 16:29:58 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/album_tracks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md

<!-- sase:links:end -->

## Description

Every declared value of an album's Choices fields gets a bob-owned, read-only Markdown page at `<album>/tracks/<field>/<value>.md` that holds every matching record (fields, featured claim, chrome-stripped body with headings one level deeper) under its own H2. `bob albums sync` is the only writer; capture and `bob records` never touch tracks; a hand-edited track is reported and never overwritten. In Obsidian a Track Card frames the page, and tracks are reachable from the Album Card, Record Card chips, the Schema cabinet, and the `]n` / `]N` walk.

## Notes

[2026-12-03T22:25:57Z · bob-cli-tv.land] DISCOVERED ISSUE (resolved in passing): 6d5b2c49d (bob-cli-tz.3) left clippy::redundant_closure at src/native/host_catalog/txn.rs:945 (.map_err(|message| changed_after_planning(message))), which stops just check/just lint before tests and fails master CI lint + macOS lint (run 47211404207). The bob-cli-tv land commit replaces it with .map_err(changed_after_planning) (behavior-identical, rustfmt-joined line); no tz action needed beyond rebasing over it.

[2026-12-03T22:41:16Z · bob-cli-tu.land] DISCOVERED ISSUE: bob-cli-tu.2 PROPOSED FOLLOW-UP #2 is independently reproduced by the bob-cli-tu lander on clean 6d5b2c49 with just check (ToolRun f80ad845ebce3f4a51980fdb9f8aa512): src/native/host_catalog/txn.rs:945 .map_err(|message| changed_after_planning(message)) triggers clippy::redundant_closure. This is the exact issue already tracked in note #1 and fixed in the other lander pending commit, so no new task. Please retain that fix when it reaches master. The added removals: Vec::new() in records/tidy.rs preserves this epic’s restamp transaction behavior.

[2026-12-03T22:46:44Z · bob-cli-tu.land] Resolution update from bob-cli-tu landing: 5249f187 has now landed on origin/master and this checkout fast-forwarded to it. It replaces the exact redundant closure from tu.2 #2 with .map_err(changed_after_planning). The follow-up proposal is resolved; no new task needed.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tz.1](bob-cli-tz.1.md) | Plugin guards: tracks are never members, records, or accidental notes | ✓ closed | small | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.10](bob-cli-tz.10.md) | Acceptance: live backfill, day-one narrowing, real Obsidian, memory | ◐ in_progress | medium | 2026-12-03 | 1 | 4 |
| [bob-cli-tz.2](bob-cli-tz.2.md) | Track model: shared projection, \`tracks:\` key, membership, and path identity | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.3](bob-cli-tz.3.md) | Guarded deletes in the host-catalog transaction | ✓ closed | small | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.4](bob-cli-tz.4.md) | Track render: the Markdown emitter, digest, and state classifier | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.5](bob-cli-tz.5.md) | Track isolation: tracks stay out of every other bob reader and writer | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.6](bob-cli-tz.6.md) | \`bob albums sync\` writes tracks; list and check report them | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.7](bob-cli-tz.7.md) | Track Card: the property card, members cabinet, rail, and record styling | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.8](bob-cli-tz.8.md) | Track UX: open the record, edit guard, stale-on-open refresh, Restore | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.9](bob-cli-tz.9.md) | Entry points: Tracks cabinet, record chips, schema chips, index headings | ✓ closed | medium | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tz: Album tracks: read one slice of an album as one beautiful page [in_progress]"]
    n1["bob-cli-tz.1: Plugin guards: tracks are never members, records, or accidental notes [closed]"]
    n2["bob-cli-tz.10: Acceptance: live backfill, day-one narrowing, real Obsidian, memory [in_progress]"]
    n3["bob-cli-tz.2: Track model: shared projection, `tracks:` key, membership, and path identity [closed]"]
    n4["bob-cli-tz.3: Guarded deletes in the host-catalog transaction [closed]"]
    n5["bob-cli-tz.4: Track render: the Markdown emitter, digest, and state classifier [closed]"]
    n6["bob-cli-tz.5: Track isolation: tracks stay out of every other bob reader and writer [closed]"]
    n7["bob-cli-tz.6: `bob albums sync` writes tracks; list and check report them [closed]"]
    n8["bob-cli-tz.7: Track Card: the property card, members cabinet, rail, and record styling [closed]"]
    n9["bob-cli-tz.8: Track UX: open the record, edit guard, stale-on-open refresh, Restore [closed]"]
    n10["bob-cli-tz.9: Entry points: Tracks cabinet, record chips, schema chips, index headings [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n7
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n7
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.1/README.md) | [bob-cli-tz.1](bob-cli-tz.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.10.md) | [bob-cli-tz.10](bob-cli-tz.10.md) | 4 |
| [bbugyi200.apollo.bob-cli-tz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.2/README.md) | [bob-cli-tz.2](bob-cli-tz.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.3/README.md) | [bob-cli-tz.3](bob-cli-tz.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.4/README.md) | [bob-cli-tz.4](bob-cli-tz.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.5/README.md) | [bob-cli-tz.5](bob-cli-tz.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.6/README.md) | [bob-cli-tz.6](bob-cli-tz.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.7/README.md) | [bob-cli-tz.7](bob-cli-tz.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.8/README.md) | [bob-cli-tz.8](bob-cli-tz.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.9/README.md) | [bob-cli-tz.9](bob-cli-tz.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.land/README.md) | [bob-cli-tz](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6d5b2c4`](https://github.com/bobs-org/bob-cli/commit/6d5b2c49dd26afd607380b93d6b5bc30db6c35ba) | feat(host-catalog): add guarded transactional removals | [bob-cli-tz.3](bob-cli-tz.3.md) | 2026-12-03 16:52:54 EST |
| bob-plugins | [`bob-plugins@f6363af`](https://github.com/bobs-org/bob-plugins/commit/f6363af5b54725cd78c919b445d961f6858dd9b8) | feat(bob-plugins): guard album tracks as generated projections | [bob-cli-tz.1](bob-cli-tz.1.md) | 2026-12-03 17:04:46 EST |
| bob-cli | [`bdfd856`](https://github.com/bobs-org/bob-cli/commit/bdfd8566fc7b7984c70428870162076d22fe8bf5) | feat(albums): extract engine-neutral projection and add tracks selection model | [bob-cli-tz.2](bob-cli-tz.2.md) | 2026-12-03 18:08:10 EST |
| bob-cli | [`f418a5b`](https://github.com/bobs-org/bob-cli/commit/f418a5b9f4abcd866fa45b75be3a11ba05116a96) | feat(albums): render and classify track projections | [bob-cli-tz.4](bob-cli-tz.4.md) | 2026-12-03 19:01:55 EST |
| bob-cli | [`d1418cf`](https://github.com/bobs-org/bob-cli/commit/d1418cf1870a35a63fc3f98f8ef414daa6e9273e) | feat(albums): isolate track projections from readers and writers | [bob-cli-tz.5](bob-cli-tz.5.md) | 2026-12-03 19:28:39 EST |
| bob-cli | [`410ab89`](https://github.com/bobs-org/bob-cli/commit/410ab8984574db5a362215922ac00f3e16bf7efe) | feat(albums): sync stored track projections and reporting | [bob-cli-tz.6](bob-cli-tz.6.md) | 2026-12-03 20:36:49 EST |
| bob-plugins | [`bob-plugins@70f4eb1`](https://github.com/bobs-org/bob-plugins/commit/70f4eb100a44264a0724d97e240dc4e0b61feb8e) | feat(bob-plugins): paint the Track Card for stored album tracks | [bob-cli-tz.7](bob-cli-tz.7.md) | 2026-12-03 21:05:12 EST |
| bob-plugins | [`bob-plugins@426ff11`](https://github.com/bobs-org/bob-plugins/commit/426ff11b5362c336c55cd300a4715465bca03f71) | feat(track-card): add track record UX and restore | [bob-cli-tz.8](bob-cli-tz.8.md) | 2026-12-03 21:45:50 EST |
| bob-plugins | [`bob-plugins@c553787`](https://github.com/bobs-org/bob-plugins/commit/c553787a94e4b0cab4caa876fa9829bd982531ec) | feat(tracks): add Tracks cabinet and track entry-point links | [bob-cli-tz.9](bob-cli-tz.9.md) | 2026-12-03 22:20:55 EST |
| bob-cli | [`6b8ccba`](https://github.com/bobs-org/bob-cli/commit/6b8ccba851d2277fb6c99251d856363fb38f2f53) | docs(memory): document album tracks | [bob-cli-tz.10](bob-cli-tz.10.md) | 2026-12-03 22:46:47 EST |
| bob-cli | [`cf6dd4f`](https://github.com/bobs-org/bob-cli/commit/cf6dd4f3ae37a8489c53613a585c58d2a4cc47a3) | fix(refs): infer parents for album track snapshots | [bob-cli-tz.10](bob-cli-tz.10.md) | 2026-12-03 23:56:26 EST |
| bob-cli | [`e473614`](https://github.com/bobs-org/bob-cli/commit/e473614d2dfb1bc96571239ff8cbd6a725c8bb84) | test(albums): update stored track expectations | [bob-cli-tz.10](bob-cli-tz.10.md) | 2026-12-04 00:20:52 EST |
| bob-cli | [`be0ab9d`](https://github.com/bobs-org/bob-cli/commit/be0ab9d0532fc078c2e2323b750d85f7a6b6c9f9) | test: update Pandoc nested callout syntax golden | [bob-cli-tz.10](bob-cli-tz.10.md) | 2026-12-04 00:41:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.land][1] | Concurrent epic touching album projection; check overlap with album editions landing | 1 |
| read-by | [agent:bob-cli-tu.land][2] | Need causal ownership and latest resolution of host_catalog redundant closure | 1 |
| read-by | [agent:bob-cli-tv.land][3] | Check whether the epic that introduced the txn.rs clippy failure is active | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ts.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tu.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tv.land/README.md

<!-- sase:referenced-by:end -->
