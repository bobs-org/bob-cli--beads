# Bead: bob-cli-13m.1.3 — \`%c:\<name\>\` reads a saved clip

[Bead Pages](../README.md) / [bob-cli-13m.1](bob-cli-13m.1.md) / bob-cli-13m.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.md) · **Assignee:** `bob-cli-13m.1.3` · **Size:** medium
**Created:** 2026-12-22 14:48:44 EST · **Closed:** 2026-12-22 17:53:31 EST
**Plan:** [202612/capture\_clip\_modifiers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md)

## Description

pinned-clips: resolve pins across capture writers, preview, mixed drafts and template refusals in bob-cli.

## Notes

[2026-12-22T22:52:52Z · bob-cli-13m.1.3] HANDOFF for expand-now (13m.1.4): (1) remove the three `cfg_attr(not(test), allow(dead_code))` attributes on of_current, of_history and save in src/native/capture_clip/pins.rs. (2) add `pending` to ClipSpanJson.source in capture_parse.rs. (3) have definition_issue refuse `%c*` in saved templates. (4) in docs/capture.md "Saved clips", drop "No capture spelling saves one yet" and the paragraph saying `%c*` is not accepted yet: the clip_pin_unavailable and bare `%c:` messages already point to `%c*`. (5) docs/reference/capture-syntax.md is within a few words of its 6,000-word lint cap, so new text there needs a trim. (6) every clip_surfaces corpus draft now also runs as saved-clip twins (assert_pinned_twin, save_clip in tests/cli/capture/clip_surfaces/mod.rs).

[2026-12-22T22:52:58Z · bob-cli-13m.1.3] PROPOSED FOLLOW-UP: make scripts/dev/bench_capture cheaper on the real vault — it checks Git status around every timed command, so 7 lanes x 20 runs x 2 binaries took 11m25s against a 5.3 GB vault snapshot while the timed commands themselves take 6-28 ms each; checking once per lane would keep the read-only guard.

[2026-12-22T22:53:31Z · bob-cli-13m.1.3] Saved clips `%c:<name>` and `%c:<name>!` now file on every surface %c does (grammar 56). Verified: every just check gate, run as separate parallel commands: cargo fmt --check, clippy with the repo gates, and all test binaries plus doctests with 0 failures (lib 10855 passed, 6 ignored; cli 5442 passed; other binaries all passed). just docs-gen, just docs-check and just check-scripts pass. Every clip_surfaces corpus draft was also run as a saved-clip twin and matched the equivalent live clip in preview, commit JSON and written bytes; dedicated tests cover pins with a provider that must not run, mixed live history, repeated sites, --clip/--no-clip, stale digests, missing or changed sources, template saves and rollback. Latency vs the pre-change build on a vault snapshot: medians level on all 7 capture lanes; dry-run-plain showed a higher p95 in the first run while docs-check was running, and re-measured alone (200 runs each) was p50 12.7/12.7 ms, p95 15.9/16.0 ms. After those runs only docs wording (re-gated by docs-check) and one Rust doc comment changed. No epic symbols remained.

## Dependencies

- **Depends on:** [bob-cli-13m.1.2](bob-cli-13m.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13m.1.4](bob-cli-13m.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13m.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.3/README.md) | [bob-cli-13m.1.3](bob-cli-13m.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`fe577bd`](https://github.com/bobs-org/bob-cli/commit/fe577bdf0a5766c478b8ed3aa52d36d62f92e1a6) | feat(capture): file a saved clip with \`%c:\<name\>\` | [bob-cli-13m.1.3](bob-cli-13m.1.3.md) | 2026-12-22 17:54:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13m.1.2][1] | Know what the next phase expects from the store | 1 |
| read-by | [agent:bob-cli-13m.1.3][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-13m.1.4][3] | Avoid duplicate follow-up notes before closing .1.4 | 3 |
| read-by | [agent:bob-cli-13m.1.7][4] | Evidence commits and verified behavior for the decision record | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.7/README.md

<!-- sase:referenced-by:end -->
