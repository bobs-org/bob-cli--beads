# Bead: bob-cli-s9.2 — Gate the Gmail receipt refresh and scope the Find-panel observer

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.2` · **Size:** medium
**Created:** 2026-11-30 10:22:03 EST · **Closed:** 2026-11-30 10:52:02 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

mail-observer: in bob-plugins, stop the whole-vault gmail list refresh firing on every save and note switch, collapse its double editor redraw, replace the document-wide MutationObserver in the cabinet absorb editor with a scoped, record-driven, disconnecting one, and strip bare DATE command values from bob spawn environments.

## Notes

[2026-11-30T15:51:47Z · bob-cli-s9.2] PROPOSED FOLLOW-UP: bob-plugins npm run docs-check generated-drift gate fails on docs/develop/decisions.md on the clean base tree too (verified via git stash); likely the sibling mac-walks phase recording the walk_marks_lazy decision — regenerate after it lands

[2026-11-30T15:52:02Z · bob-cli-s9.2] mail-observer done in bob-plugins (deployed to athena vault as descendant of landed 1c01e1a): gmail receipt refresh now gated — resolved unsubscribed, changed relevance-filtered, activation under a 60s TTL, shared-api refresh through the 60s freshness gate with coalesced waiters, double editor redraw collapsed to one combined dispatch; 240wg MutationObserver scoped to claimed editor roots + shallow body, record-driven, rAF-debounced, disconnecting on last release (siblings audited: already scoped); bare DATE date/gdate stripped from both spawn env builders. bob-cli docs/mail-link-marks.md + docs/bob-mail.md note the minute window. Verified: build+build:check, full unit suite 10625 pass/0 fail, perf 28/28, bob-cli just docs-check; plugins sync landed both bundles. One PROPOSED FOLLOW-UP recorded: pre-existing decisions.md docs-check drift reproduces on clean base.

## Dependencies

- **Blocks:** [bob-cli-s9.14](bob-cli-s9.14.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.15](bob-cli-s9.15.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.16](bob-cli-s9.16.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.2/README.md) | [bob-cli-s9.2](bob-cli-s9.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8ab7f02`](https://github.com/bobs-org/bob-cli/commit/8ab7f0282a0837f26becc7f1d967ede1a97c5281) | docs(mail-link-marks): note the minute freshness window for activation revalidation | [bob-cli-s9.2](bob-cli-s9.2.md) | 2026-11-30 10:53:23 EST |
| bob-plugins | [`bob-plugins@443f9e7`](https://github.com/bobs-org/bob-plugins/commit/443f9e7eb707265dbdf9086780b55600b2a7dfa6) | feat(mail-observer): gate gmail receipt refresh and scope the Find-panel observer | [bob-cli-s9.2](bob-cli-s9.2.md) | 2026-11-30 10:54:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gm.f0][3] | Follow-up risk review: check worker notes on in-progress phases for new breakage facts | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
