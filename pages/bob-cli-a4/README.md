# Bead: bob-cli-a4 — Refresh Bob Refs browse documentation images after NOW change

[Bead Pages](../README.md) / bob-cli-a4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.12e.f0.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.12e.f0.w0.md) · **Size:** small
**Created:** 2026-10-20 10:11:27 EDT · **Closed:** 2026-10-27 14:18:34 EDT

## Description

After the Bob Refs NOW section and pill wording change lands and master CI is green, run just docs-media in bob-mac-capture, confirm both Refs browse images show NOW and the updated why-here wording, then commit the images together with docs/media.yml. Do not refresh before master CI is green.

---

\## Bug

- **Location:** `bob-mac-capture/docs/images/refs-browse.png, refs-browse-dark.png, docs/media.yml`

The current committed images are generated from the pre-change UI and show TODAY plus In Today · BLOG Pomodoro; after the section rename they will not match the rendered panel. Once the change lands and master CI is green, run just docs-media and inspect both images.

The published Bob Refs docs would show headers and why-here copy that disagree with the shipped UI.

## Notes

[2026-10-27T18:18:34Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.6.land] Imported Bob Refs browse images from green master run 40545781911 (headSha de57e2b7ef06e4421d6e0f07fbacffaf776f2f39, contains 3dbbbf9, every required CI step passed including Test/Bundle/install) via just docs-media. docs/media.yml provenance records run 40545781911, commit de57e2b7ef06e4421d6e0f07fbacffaf776f2f39, created 2026-10-27T16:56:19Z. PNG bytes matched the already-committed browse images; light and dark refs-browse both show NOW 1, Team Fit Review, and Now · BLOG Pomodoro. just docs-check passed with this bob-cli tree as BOB_CLI_DIR.

## References

- [plan:202610/refs\_now\_section.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/refs_now_section.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-a4: Refresh Bob Refs browse documentation images after NOW change [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1jl--code][1] | Compare the prior Bob Refs docs-image refresh task to the idle-agenda docs-media follow-up | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land][2] | Batch-18 planning: need candidate scope and actionability | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jl.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
