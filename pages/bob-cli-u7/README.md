# Bead: bob-cli-u7 — Vault-note -f overwrite preserves projected Markdown from before asset preparation

[Bead Pages](../README.md) / bob-cli-u7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ts.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md) · **Size:** small
**Created:** 2026-12-03 19:05:33 EST · **Closed:** 2026-12-12 18:04:55 EST

## Description

Recorded as an out-of-scope pre-existing glitch by the bob-cli-ts plan (plan:202612/album_reading_editions.md, "Out of scope"); located by the bob-cli-ts land agent on 2026-12-03 at bdfd8566f.

In src/native/highlights_ref/create.rs `overwrite_vault_note`, `store_bytes_owned` is cloned from `snapshot.projected_markdown` (~line 2473) before `note_snapshot::assets::prepare(&mut snapshot)` runs (~line 2557), so the preserved source stored for a `-f overwrite` vault-note snapshot is the projected Markdown from before asset preparation (image/asset paths not yet rewritten), unlike the ordinary create path (~line 3058) which prepares assets first.

Fix: capture the store bytes after asset preparation in the overwrite path (mirror the create path), and add a test that a same-day `-f overwrite` of a note with an image stores the same projected bytes an ordinary create would. Respect decisions:reference-sources-are-preserved-write-once.

Impact: `.bob/ref-sources/<type>/<stem>--<hash>/source.md` for overwritten snapshots does not match what was rendered, so re-renders and `-L` narration from the preserved source can reference unprepared asset paths.

---

\## Bug

- **Location:** `src/native/highlights_ref/create.rs overwrite_vault_note store_bytes_owned (~2473) vs assets::prepare (~2557)`

Same-day bob ref create <note-with-image> -f overwrite, then compare .bob/ref-sources/notes/<stem>--*/source.md image paths with the kept workdir projected.md

Preserved source for overwritten snapshots differs from what was rendered

## Notes

[2026-12-12T23:04:55Z · bob-cli-x9.8] Fixed: overwrite_vault_note now runs assets::prepare once before planning, and the planned store path, stored bytes, and render all use that prepared Markdown. Failing before: vault_note_same_day_overwrite_preserves_the_markdown_it_rendered planned harbor_261016--f9694060092e where create had saved --430c11564d09 for the same note. Passing after, with all 82 highlights::overwrite tests and full just check (exit 0). -M is unchanged; existing stores are not touched.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u7: Vault-note -f overwrite preserves projected Markdown from before asset preparation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.8][1] | Need the bug detail | 1 |
| read-by | [agent:research.6i.cdx][2] | Independently verify high-impact task-bead bug candidates | 2 |
| read-by | [agent:research.6i.final][3] | Lead researcher: verify status/size of candidate beads for consolidated bug-fix ranking | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md

<!-- sase:referenced-by:end -->
