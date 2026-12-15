# Bead: bob-cli-cy — bob ref create on apollo wrote a saved-source store but no source\_markdown pointer (muse\_commentary\_missing\_from\_exec\_stream)

[Bead Pages](../README.md) / bob-cli-cy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ct.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ct.land/README.md) · **Size:** large
**Created:** 2026-10-26 21:54:05 EDT · **Closed:** 2026-10-27 06:16:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-co][1] | attach-source backfill gaps; attach-source is the likely repair for this orphan |
| related | [bead:bob-cli-op][2] | Same symptom family (missing source_markdown) but different root cause: cy was the direct-create path dropping the pointer for one ref; op is the ingest path never writing the store at all |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-co/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-op/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `~/bob ref/chat/muse_commentary_missing_from_exec_stream.md (no source_markdown) and .bob/ref-sources/chat/muse_commentary_missing_from_exec_stream--ed2f4a29e3e3; writer: src/native/highlights_ref/create.rs source-store/pointer path`

Found by epic bob-cli-ct's land agent while confirming recatalog coverage in ~/bob on athena. 237 of 238 `.bob/ref-sources/*/*/code.json` stores now have `links`. The one store without links is `.bob/ref-sources/chat/muse_commentary_missing_from_exec_stream--ed2f4a29e3e3`. It is an orphan: `ref/chat/muse_commentary_missing_from_exec_stream.md` has no `source_markdown:` frontmatter pointer and never had one (`git log -p` on the note shows a single commit with no pointer). `bob ref recatalog` therefore correctly saw no eligible store.

History:

- Vault commit 6beb2dad7 (2026-10-26 18:53:56Z, `vault(apollo): 2 files`) auto-synced the store's `code.json` and `source.md` from apollo. Its `code.json` records `renderer.bob = 0.3.1` (a dev build), `route = markdown`, and an origin under the sase research sidecar.
- Two seconds later, bob's own scoped commit d679d5151 (`bob ref create: ingest chat/muse_commentary_missing_from_exec_stream`) wrote the reference note without the pointer.

So one `bob ref create` on apollo wrote the store but not the pointer. The root cause is unknown. It could be a dev build between the store-writer and pointer-writer commits, or a create path (for example the SASE research hook) that skips the pointer.


The reference loses code copy, link copy, and Markdown copy on the Mac until the pointer is repaired (for example by bob ref attach-source). If a create path still skips the pointer, every future reference from that path is orphaned the same way; bob ref doctor reports orphans but nothing prevents them.

## Notes

[2026-10-27T10:16:06Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land] Resolved by batch-16 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.2 in bob-cli 017b6927. Root cause: both PDF sync executors (execute_pdf_sync_v1/v2 in highlights_ref/sync.rs) rebuilt pipeline_metadata and dropped the planned stable_metadata.source_markdown, so a create that saved its source store filed the note without the pointer. The omission dates to the store writer 009060f9. Fix: both executors carry the planned pointer. write_for_create re-reads the content-addressed store before returning a pointer. Birth-store derivation requires verified bytes. Create intake receives the expected pointer, refuses or queues before ingest when the plan lacks it or the store does not verify for the installed PDF, and checks the persisted note afterwards. Doctor's orphan row now names an attach-source preview. Regressions: highlights_ref/tests/marker_write.rs, tests/cli/highlights/{store_gaps,ingest,doctor_library}.rs. The one live orphan (ref/chat/muse_commentary_missing_from_exec_stream) was repaired by Bryan-approved gate custom-7255eeae-f6c8-4b06-83bf-38a0f7020088 (attach-source; vault commit b1d89772). Post-repair bob ref show/code/links/marker reads confirmed it. The lander verified the source diff. Ubuntu and lint CI are green on 017b6927; its only macOS failure was the unrelated presenter test fixed in c2b69089. just check passed with 6183 tests on c2b69089.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cy: bob ref create on apollo wrote a saved-source store but no source_markdown pointer (muse_commentary_missing_from_exec_stream) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][1] | Lander: verify target task scope and notes before closing or routing evidence | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][2] | Batch-16 ranking: need full typed body | 2 |
| read-by | [agent:research.5r.final][3] | Check whether the ingest-path source-store gap is a duplicate of this closed report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5r.final/README.md

<!-- sase:referenced-by:end -->
