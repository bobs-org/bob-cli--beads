# Bead: bob-cli-ai — Split embedded assets into a bob-obsidian-assets crate before the package outgrows the size cap

[Bead Pages](../README.md) / bob-cli-ai

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ac.land` · **Size:** large
**Created:** 2026-10-21 00:32:50 EDT · **Closed:** 2026-10-27 18:48:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ac][1] | Release-train epic that added just package-check and ruled the assets split out of scope |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ac/README.md

<!-- sase:links:end -->

## Description

Move the large embedded third-party assets (web-clip fonts under
`scripts/web_clip/fonts/`, `scripts/web_clip/vendor/mermaid.min.js`,
`scripts/web_clip/vendor/defuddle.full.js`, and the large `assets/` payloads) into a
separate `bob-obsidian-assets` crate that `bob-obsidian` depends on, so each crate stays
well under crates.io's 10 MiB compressed cap. `just package-check`
(`tools/release/package_check.py`) measured the `bob-obsidian` .crate at 7.77–7.79 MiB
on 2026-10-20/21 (bob-cli-ac.2 and .4 notes). It warns above 8 MiB (a `::warning::` in
CI's package job) and fails above 9 MiB, so about 0.2 MiB of headroom is left. Design
questions: keep `include_bytes!` access, version the assets crate separately or in
lockstep, and decide whether release-plz handles the assets crate in the same workspace.
Note that `docs/develop/releases/keep-the-package-under-the-size-cap.md` documents this
escalation and forbids `publish_no_verify`. Proposed by bob-cli-ac.8 (PROPOSED FOLLOW-UP
note #3). That note framed the trigger as GitHub Release archive limits. The real
constraint is the crate-size gate, not Release assets (GitHub allows 2 GiB per asset).

---

\## Feature proposal

Move the large embedded third-party assets (web-clip fonts under
`scripts/web_clip/fonts/`, `scripts/web_clip/vendor/mermaid.min.js`,
`scripts/web_clip/vendor/defuddle.full.js`, and the large `assets/` payloads) into a
separate `bob-obsidian-assets` crate that `bob-obsidian` depends on, so each crate stays
well under crates.io's 10 MiB compressed cap. `just package-check`
(`tools/release/package_check.py`) measured the `bob-obsidian` .crate at 7.77–7.79 MiB
on 2026-10-20/21 (bob-cli-ac.2 and .4 notes). It warns above 8 MiB (a `::warning::` in
CI's package job) and fails above 9 MiB, so about 0.2 MiB of headroom is left. Design
questions: keep `include_bytes!` access, version the assets crate separately or in
lockstep, and decide whether release-plz handles the assets crate in the same workspace.
Note that `docs/develop/releases/keep-the-package-under-the-size-cap.md` documents this
escalation and forbids `publish_no_verify`. Proposed by bob-cli-ac.8 (PROPOSED FOLLOW-UP
note #3). That note framed the trigger as GitHub Release archive limits. The real
constraint is the crate-size gate, not Release assets (GitHub allows 2 GiB per asset).


The release-train epic bob-cli-ac explicitly ruled the assets split out of scope, and
its decision record names "the size cap forces the assets split" as a reopen trigger.
The package is ~0.2 MiB under the 8 MiB warning, so the split needs planning before CI
starts warning and then failing.

## Notes

[2026-10-27T18:42:55Z · 14v] TRIAGE 2026-10-27: latest green master package job (run 40552594864, bab568fc, v0.4.0) measured the bob-obsidian .crate at 8,216,260 bytes (7.84 MiB, 78.4% of the 10 MiB cap), up from 7.77–7.79 MiB on 2026-10-20/21. That leaves about 0.16 MiB before package_check.py's 8 MiB warning and about 1.16 MiB before its 9 MiB failure.

[2026-10-27T22:48:21Z · bob-cli-da.land] Selected split_now delivered in b63e5a04, 3cc63511 and 232d68c0. Independently byte-compared all 24 relocated payload/notice/provenance files and all 27 installed support paths/executable flags. include_bytes assets API and shared print-font facade are intact. Reviewed per-package license/size/full verification gate, source and installed fallbacks, independent versions, unique tags, root-only binary outputs and daily train. Nested closeout full package verification measured root 3,227,889B (3.08MiB), assets 5,004,754B (4.77MiB), versus root baseline 8,220,034B; each is comfortably below 8MiB warning and 9MiB failure. Fresh release-tool suite passed 110/110. Nested source/installed adapter and docs gates passed. Existing just check failures are the themes split catalog/kinds defects owned by bob-cli-db, not the assets split.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ai: Split embedded assets into a bob-obsidian-assets crate before the package outgrows the size cap [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.4][1] | Need the package size cap this phase must measure against | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-da.4.1.land--1][3] | Confirm the original assets-size task remains open for the containing epic lander, per the latest user boundary | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-da.4.1.land.md

<!-- sase:referenced-by:end -->
