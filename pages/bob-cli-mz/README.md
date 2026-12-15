# Bead: bob-cli-mz — docs-check generated glossary omits the item-start dot route alias

[Bead Pages](../README.md) / bob-cli-mz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-my.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md) · **Size:** small
**Created:** 2026-11-17 22:09:31 EST · **Closed:** 2026-11-17 22:42:03 EST

## Description

On clean master 2f14eef5, just docs-check passes lint then fails generated drift solely for docs/reference/glossary.md. The generator diff contains only the Capture Alias dot-to-route bullet: the committed page lacks the item-start dot form added by 9b8ab39c. Regenerate the page with the canonical docs tooling and verify just docs-check. Both proposing phases reported the same issue on their clean bases. Same-type and all-task searches plus the 68-task last-week sweep found no semantic duplicate: b6 tracks the already-resolved decisions page, not this glossary node. Reviewed all 14 active epic scopes; this standalone dot-route documentation change belongs to none of them. No memory behavior change is needed.

---

\## CI failure

- **Node:** `just docs-check / generated drift / docs/reference/glossary.md`

Deterministic generated output differs by the item-start dot route alias paragraph; independently reproduced after both proposing phases reported it on clean base trees.

## Notes

[2026-11-18T03:15:27Z · bob-cli-ms.land] bob-cli-ms landing (ms.7 note #4 proposed the same regen) regenerates docs/reference/glossary.md with uv run --project tools/docs bob-docs gen in its landing commit; afterwards just docs-check passes the generated-drift stage. Once that commit is on master this task needs only verification and close.

[2026-11-18T03:42:03Z · bob-cli-n5.1] Verified landed fix 03ab2b3d (regenerated docs/reference/glossary.md item-start dot route alias from canonical generator). just docs-gen clean; just docs-check lint + generated-drift + build + links stages pass; sase tool run check (just check) exit 0. Only remaining docs-check failures are the pre-existing test_contracts 52-vs-51/README-hash drift from c50f8895, identical on base 2f14eef5, recorded as PROPOSED FOLLOW-UP on bob-cli-n5.1.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-mz: docs-check generated glossary omits the item-start dot route alias [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ms.land][1] | Glossary drift task overlaps the ms.7 #4 follow-up I regenerated | 1 |
| read-by | [agent:bob-cli-n5.5][2] | Check prior task status | 1 |
| read-by | [agent:bob-cli-n5.land][3] | Need task scope and notes to verify the epic resolved it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ms.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n5.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md

<!-- sase:referenced-by:end -->
