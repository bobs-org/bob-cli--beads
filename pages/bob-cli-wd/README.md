# Bead: bob-cli-wd — Capture writes #task lines into prose notes on a plain @\<prose-route\> item

[Bead Pages](../README.md) / bob-cli-wd

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8u.cld` · **Size:** medium
**Created:** 2026-12-09 15:10:20 EST · **Closed:** 2026-12-10 13:33:21 EST

## Description

Capture writes `#task` lines into prose notes. A plain `@<prose-route> text` item is planned as an ordinary task, although prose notes must never hold `#task` lines (glossary `prose-note`; decision `prose-notes-are-owned-prose`; the prose formatter refuses such a note with `holds-tasks`, see `docs/prose.md`).

Likely root cause: capture's route resolution treats any vault-root `<route>.md` as a task destination unless it is a notebook or album/record route. Prose detection (`destination_is_prose` → `frontmatter_is_prose`) is only consulted in `src/native/capture/sections.rs` for `#section` heading identity, never to refuse a task item.

Expected: on a prose route, capture refuses a task item with zero writes and a teaching rewrite to the section-bullet form (`@sase_blog_contents#<section> text`), which already works. `capture-parse` should report the same diagnostic so Bob Mac Capture shows it live. Document it in `docs/capture.md` (Routing and Section bullets).

Context: found while researching vault task `^album-nbook-prose-file-cmpl` (`@3` prose-scoped route completion), which would make prose routes one keystroke away. The research recommends fixing this first: research:202612/capture_route_scopes__cld.md.

---

\## Bug

- **Location:** `src/native/capture (route destination planning; prose check only in capture/sections.rs destination_is_prose)`

cd ~/bob && bob capture --dry-run --no-clip "@sase_blog_contents test idea"  → "[dry-run] ok would capture sase_blog_contents.md / - [ ] #task test idea [created::2026-12-09]". sase_blog_contents.md has type: "[[prose]]". Compare "@sase_blog_contents#agent test idea", which correctly writes a plain section bullet.

Leaves the prose note holding a #task, so bob prose format refuses the whole note (holds-tasks) and the task lives in an author-owned prose note. Low frequency today (2 prose notes), but @3 route scopes would make it a one-keystroke mistake.

## Notes

[2026-12-10T18:33:21Z · bob-cli-we.land] Verified by the bob-cli-we land agent on master 2687e202 with installed bob: bob capture --dry-run --no-clip '@sase_blog_contents test idea' now refuses (exit 2) with 'sase_blog_contents.md is a prose note and holds no tasks — capture a section bullet with @sase_blog_contents#section <text>'; the trailing form also refuses; capture-parse reports prose_holds_no_tasks so Mac Capture shows it live; '@sase_blog_contents#agent test idea' still writes a plain section bullet. docs/capture.md and docs/prose.md document the refusal (32c1ddc3). CLI tests: tests/cli/capture/prose_home.rs.

## References

- file:explicit:665c16e2d8f748ce028f9302

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wd: Capture writes #task lines into prose notes on a plain @&lt;prose-route&gt; item [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.land][1] | Possibly fixed by bob-cli-we.1 prose refusal; check whether it is a duplicate the epic resolved | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md

<!-- sase:referenced-by:end -->
