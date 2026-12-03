# Bead: bob-cli-tz — Album tracks: read one slice of an album as one beautiful page

[Bead Pages](../README.md) / bob-cli-tz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.land`
**Created:** 2026-12-03 16:29:58 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

Every declared value of an album's Choices fields gets a bob-owned, read-only Markdown page at `<album>/tracks/<field>/<value>.md` that holds every matching record (fields, featured claim, chrome-stripped body with headings one level deeper) under its own H2. `bob albums sync` is the only writer; capture and `bob records` never touch tracks; a hand-edited track is reported and never overwritten. In Obsidian a Track Card frames the page, and tracks are reachable from the Album Card, Record Card chips, the Schema cabinet, and the `]n` / `]N` walk.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tz.1](bob-cli-tz.1.md) | Plugin guards: tracks are never members, records, or accidental notes | ✓ closed | small | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.10](bob-cli-tz.10.md) | Acceptance: live backfill, day-one narrowing, real Obsidian, memory | ◐ in_progress | medium | 2026-12-03 | 1 | 0 |
| [bob-cli-tz.2](bob-cli-tz.2.md) | Track model: shared projection, \`tracks:\` key, membership, and path identity | ◐ in_progress | medium | 2026-12-03 | 1 | 0 |
| [bob-cli-tz.3](bob-cli-tz.3.md) | Guarded deletes in the host-catalog transaction | ✓ closed | small | 2026-12-03 | 1 | 0 |
| [bob-cli-tz.4](bob-cli-tz.4.md) | Track render: the Markdown emitter, digest, and state classifier | ◐ in_progress | medium | 2026-12-03 | 1 | 0 |
| [bob-cli-tz.5](bob-cli-tz.5.md) | Track isolation: tracks stay out of every other bob reader and writer | ◐ in_progress | medium | 2026-12-03 | 1 | 0 |
| [bob-cli-tz.6](bob-cli-tz.6.md) | \`bob albums sync\` writes tracks; list and check report them | ◐ in_progress | medium | 2026-12-03 | 1 | 0 |
| [bob-cli-tz.7](bob-cli-tz.7.md) | Track Card: the property card, members cabinet, rail, and record styling | ◐ in_progress | medium | 2026-12-03 | 1 | 0 |
| [bob-cli-tz.8](bob-cli-tz.8.md) | Track UX: open the record, edit guard, stale-on-open refresh, Restore | ◐ in_progress | medium | 2026-12-03 | 1 | 0 |
| [bob-cli-tz.9](bob-cli-tz.9.md) | Entry points: Tracks cabinet, record chips, schema chips, index headings | ◐ in_progress | medium | 2026-12-03 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tz: Album tracks: read one slice of an album as one beautiful page [in_progress]"]
    n1["bob-cli-tz.1: Plugin guards: tracks are never members, records, or accidental notes [closed]"]
    n2["bob-cli-tz.10: Acceptance: live backfill, day-one narrowing, real Obsidian, memory [in_progress]"]
    n3["bob-cli-tz.2: Track model: shared projection, `tracks:` key, membership, and path identity [in_progress]"]
    n4["bob-cli-tz.3: Guarded deletes in the host-catalog transaction [closed]"]
    n5["bob-cli-tz.4: Track render: the Markdown emitter, digest, and state classifier [in_progress]"]
    n6["bob-cli-tz.5: Track isolation: tracks stay out of every other bob reader and writer [in_progress]"]
    n7["bob-cli-tz.6: `bob albums sync` writes tracks; list and check report them [in_progress]"]
    n8["bob-cli-tz.7: Track Card: the property card, members cabinet, rail, and record styling [in_progress]"]
    n9["bob-cli-tz.8: Track UX: open the record, edit guard, stale-on-open refresh, Restore [in_progress]"]
    n10["bob-cli-tz.9: Entry points: Tracks cabinet, record chips, schema chips, index headings [in_progress]"]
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
| [bbugyi200.apollo.bob-cli-tz.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.10/README.md) | [bob-cli-tz.10](bob-cli-tz.10.md) | 0 |
| [bbugyi200.apollo.bob-cli-tz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.2/README.md) | [bob-cli-tz.2](bob-cli-tz.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-tz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.3/README.md) | [bob-cli-tz.3](bob-cli-tz.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-tz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.4/README.md) | [bob-cli-tz.4](bob-cli-tz.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-tz.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.5/README.md) | [bob-cli-tz.5](bob-cli-tz.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-tz.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.6/README.md) | [bob-cli-tz.6](bob-cli-tz.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-tz.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.7/README.md) | [bob-cli-tz.7](bob-cli-tz.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-tz.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.8/README.md) | [bob-cli-tz.8](bob-cli-tz.8.md) | 0 |
| [bbugyi200.apollo.bob-cli-tz.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.9/README.md) | [bob-cli-tz.9](bob-cli-tz.9.md) | 0 |
| [bbugyi200.apollo.bob-cli-tz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.land/README.md) | [bob-cli-tz](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@f6363af`](https://github.com/bobs-org/bob-plugins/commit/f6363af5b54725cd78c919b445d961f6858dd9b8) | feat(bob-plugins): guard album tracks as generated projections | [bob-cli-tz.1](bob-cli-tz.1.md) | 2026-12-03 17:04:46 EST |
