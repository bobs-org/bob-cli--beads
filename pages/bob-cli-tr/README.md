# Bead: bob-cli-tr — Capture panel Gap Time ribbon redesign with the start-now gap cost

[Bead Pages](../README.md) / bob-cli-tr

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jh](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jh.md) · **Assignee:** `bob-cli-tr.land`
**Created:** 2026-12-03 09:45:49 EST · **Closed:** 2026-12-03 16:31:33 EST
**Plan:** [202612/capture\_gap\_ribbon.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_gap_ribbon.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_gap_ribbon.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_gap_ribbon.md

<!-- sase:links:end -->

## Description

The idle capture panel's day ribbon renders cleanly at every width and in both appearances. It makes today's total Gap Time its clearest number. While a gap is open, it shows exactly how much Gap Time a bare `=` started right now would add. Bob computes that number with the start writer's own rules.

## Notes

[2026-12-03T19:14:45Z · bob-cli-tr.land] FOLLOW-UP TRIAGE: Reviewed every note on tr.1–tr.4. The only PROPOSED FOLLOW-UP is tr.1 note #1 (three pre-existing collapsible_if failures). Used sase_new_task, searched CI tasks across all statuses, swept last-week CI tasks, and inspected active epic scopes. It duplicates bob-cli-tf; added +1 with tr.1 attribution and current source/blame evidence (all three sites from 07aef50cf, closed bob-cli-sr). No active epic caused these sites; no new task created. No other proposals to decline. The start-now correctness/performance and presentation gaps found during this audit remain tr work.

[2026-12-03T19:18:57Z · bob-cli-tr.land] LAND AUDIT: Read the epic, every tr.1–tr.4 note, approved plan, governing decision records, bob-cli commits 93ffd7ad/c37870e7 and Mac bc20dd87/2cf367df/1dad917c, plus actual Rust/Swift/schema/tests/docs. Confirmed Mac CI 47172769632 succeeded at 87f0b434 and inspected 533/760 start-now render PNGs. Epic remains incomplete: (1) isolated installed-bob reproduction at 2026-11-29 09:03 with closed 0800-0830 and next MEET linked to 1000-1030 promises 09:05/+35m but real bare = writes 1000-1030. Source confirms bare_start_interval_with handles only overlapping MEET while the writer subsequently falls back to next placeholder and apply_meet_rule replaces timing. (2) start_now loops 61 full resolver calls and creates DiskCloseVault; MEET evaluation reparses/enriches event clocks and can read root notes, contrary to the accepted 13-call/no-extra-reads cost. Original benchmark was fixture-only. (3) Mac liveEdgeMinutes floors elapsed duration from as_of: 09:05:50 to 09:06:00 selects 09:05, so the new projection can be one wall minute stale. (4) ViewThatFits has outer horizontal fixedSize; existing short fixtures do not exercise its shortening ladder. Now-marker center can equal width, clipping half the 1.5pt stroke. (5) docs/gap-time.md contradicts the partial-quality orange exception and reverses Calendar free-label priority. Post-start drift reviewed through fetched bob-cli c37870e7 / Mac 6debe14d: album/PDF/callout and performance-doc commits need no ribbon integration; Mac alias and completion-cache epoch changes are separate from agenda. No newer origin/master commits in either checkout. All phase notes reviewed; follow-up outcome is recorded in note #1. epic-symbols is clean, no parent_bead. Validated medium tale sase_plan_gap_ribbon_finish.md covers only remaining epic work and requires its coder to perform this epic closeout itself, without waiting for its final commit/push.

[2026-12-03T19:32:04Z · 1jl--code] DISCOVERED ISSUE: plan:202612/gap_work_red_green.md changes the idle agenda's settled Gaps and Worked metric styling, while docs/images/capture-agenda.png and capture-agenda-dark.png remain generated from the earlier agenda-headline render (docs/media.yml, run 44334788283 / commit 504531ef). They need regeneration only after green master CI. This is directly related to the ribbon presentation work; the existing post-green docs-media task bob-cli-fg now covers the refresh, so no duplicate task was filed.

[2026-12-03T21:31:33Z · bob-cli-tr.land--1] gap_ribbon_finish land: writer-exact start-now projection (bare_start_final_interval_with shares writer ceil/placeholder/calendar-run/late-join-clamp/default-fit; None vault, fake-vault zero-read proof, 1h budget test; bench debug real vault 20 warm: 435.6/451.3ms to 296.4/313.9ms); Mac wall-minute floor fix, outer fixedSize removal, 1.5pt marker clamp, start-now-long 533pt hint-then-now ladder fixture. Evidence: exact-SHA macOS run 47200478375 green (all required checks, render-fixtures uploaded); inspected 46 day-ribbon PNGs incl start-now/start-now-long 533+760 light/dark/high-contrast — no clipping, no notch-as-gap, no overlap, no out-of-slot labels. Gates: just docs-check pass, portable-check 3065 pass, focused Rust suites pass (start-now 8, e2e 5, meet_event_run 13, event_conflict 12); just lint fails only on known bob-cli-tf collapsible_if sites (pomodoro_close.rs:368,385 clip_placement.rs:489 from 07aef50cf, unrelated). Post-start review: bob-cli origin/master +369985d5 records-test only; mac 518f9faa agenda metric colors already in inspected snapshot, covered post-green by bob-cli-fg; no new ribbon overlap. All children closed (tr.1-tr.4 done); epic-symbols clean. tr.1 lint follow-up duplicates bob-cli-tf (+1 recorded, no new bead).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tr.1](bob-cli-tr.1.md) | bob emits day\_span.start\_now | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tr.2](bob-cli-tr.2.md) | Redraw the day ribbon and fix Calendar rail labels | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tr.3](bob-cli-tr.3.md) | Paint the start-now projection | ✓ closed | medium | 2026-12-03 | 1 | 2 |
| [bob-cli-tr.4](bob-cli-tr.4.md) | Shared Gap Time docs and the decision record | ✓ closed | small | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tr: Capture panel Gap Time ribbon redesign with the start-now gap cost [closed]"]
    n1["bob-cli-tr.1: bob emits day_span.start_now [closed]"]
    n2["bob-cli-tr.2: Redraw the day ribbon and fix Calendar rail labels [closed]"]
    n3["bob-cli-tr.3: Paint the start-now projection [closed]"]
    n4["bob-cli-tr.4: Shared Gap Time docs and the decision record [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tr.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.1/README.md) | [bob-cli-tr.1](bob-cli-tr.1.md) | 1 |
| [bbugyi200.athena.bob-cli-tr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.2.md) | [bob-cli-tr.2](bob-cli-tr.2.md) | 1 |
| [bbugyi200.athena.bob-cli-tr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.3.md) | [bob-cli-tr.3](bob-cli-tr.3.md) | 2 |
| [bbugyi200.athena.bob-cli-tr.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.4/README.md) | [bob-cli-tr.4](bob-cli-tr.4.md) | 1 |
| [bbugyi200.athena.bob-cli-tr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.land.md) | [bob-cli-tr](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@bc20dd8`](https://github.com/bobs-org/bob-mac-capture/commit/bc20dd87d057e6a676c63bd714c8f98f583442bd) | feat(agenda): redraw the Gap Time day ribbon and align Calendar rail labels | [bob-cli-tr.2](bob-cli-tr.2.md) | 2026-12-03 10:28:44 EST |
| bob-cli | [`93ffd7a`](https://github.com/bobs-org/bob-cli/commit/93ffd7ad392bbc6be48ef32f58853bca6c2335cc) | feat(capture): emit day\_span.start\_now projection for bare = starts | [bob-cli-tr.1](bob-cli-tr.1.md) | 2026-12-03 10:45:22 EST |
| bob-mac-capture | [`bob-mac-capture@2cf367d`](https://github.com/bobs-org/bob-mac-capture/commit/2cf367df99f10ad7625d07fb1e9e9b3f8ae8b6d8) | feat(mac-capture): show Bob start-now gap cost | [bob-cli-tr.3](bob-cli-tr.3.md) | 2026-12-03 11:31:18 EST |
| bob-mac-capture | [`bob-mac-capture@1dad917`](https://github.com/bobs-org/bob-mac-capture/commit/1dad917cf3df8c18a0d8fa6a5b861fbf5071522f) | test(capture): add generated start-now agenda fixture | [bob-cli-tr.3](bob-cli-tr.3.md) | 2026-12-03 12:16:48 EST |
| bob-cli | [`c37870e`](https://github.com/bobs-org/bob-cli/commit/c37870e7bf058695724feb06c1a39d95101f818a) | docs(gap-time): record the channel ribbon and start-now decision | [bob-cli-tr.4](bob-cli-tr.4.md) | 2026-12-03 14:09:10 EST |
| bob-cli | [`834b974`](https://github.com/bobs-org/bob-cli/commit/834b974815acc88cdd6b9a05c2722b3d963bee68) | feat(capture): finish start-now ribbon with writer-exact projection | [bob-cli-tr](README.md) | 2026-12-03 15:42:37 EST |
| bob-mac-capture | [`bob-mac-capture@06c8c8f`](https://github.com/bobs-org/bob-mac-capture/commit/06c8c8fc3097e0bcca6cf0bd5df6e47262349dca) | fix(agenda): finish start-now ribbon clock, ladder, and marker | [bob-cli-tr](README.md) | 2026-12-03 15:50:37 EST |
| bob-cli--plans | [`bob-cli--plans@4329c0f`](https://github.com/bobs-org/bob-cli--plans/commit/4329c0f61b06c92e2879f647b6fde5cd2d3b92f5) | docs(plans): mark capture\_gap\_ribbon done after green macOS CI and epic close | [bob-cli-tr](README.md) | 2026-12-03 16:32:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1jl--code][1] | Need the active capture ribbon epic scope before recording a related docs-media follow-up | 1 |
| read-by | [agent:bob-cli-tr.1][2] | Need epic scope | 1 |
| read-by | [agent:bob-cli-tr.4][3] | epic scope | 1 |
| read-by | [agent:bob-cli-tr.land--1][4] | Recheck parent_bead after close | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jl.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tr.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.land.md

<!-- sase:referenced-by:end -->
