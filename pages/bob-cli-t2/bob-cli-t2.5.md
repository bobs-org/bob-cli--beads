# Bead: bob-cli-t2.5 — Offer engine and bob gaps offer

[Bead Pages](../README.md) / [bob-cli-t2](README.md) / bob-cli-t2.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.5` · **Size:** small
**Created:** 2026-12-02 13:32:20 EST · **Closed:** 2026-12-02 17:01:55 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

## Description

offers: add the pure offer engine (settled back-gap and late-close tail rules) and the `bob gaps offer` client protocol command.

## Notes

[2026-12-02T22:01:43Z · bob-cli-t2.5] PROPOSED FOLLOW-UP: just lint fails on HEAD outside this phase — clippy::collapsible_if in src/native/capture_drawers.rs:491 and :648 and src/native/relation_labels/scan.rs:224 and :490, plus clippy::items_after_test_module in src/native/capture_complete/cli.rs:584 (bob-cli-sb tracks different collapsible_if sites in env.rs/ob.rs)

[2026-12-02T22:01:55Z · bob-cli-t2.5] Offer engine (started/tail_recorded/closed, StretchRole head skip, join-attached silence, YYYY-MM-DD@HHMM key) plus bob gaps offer -l LINE client protocol. Verified: cargo test --lib native::gap_notes (45) and cargo test --test cli gap_notes_offer (5); cargo fmt --all -- --check; just docs-gen; sase bead epic-symbols empty. just lint fails identically on HEAD outside this phase (see PROPOSED FOLLOW-UP).

## Dependencies

- **Depends on:** [bob-cli-t2.4](bob-cli-t2.4.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t2.6](bob-cli-t2.6.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t2.7](bob-cli-t2.7.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.5/README.md) | [bob-cli-t2.5](bob-cli-t2.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`555956f`](https://github.com/bobs-org/bob-cli/commit/555956f5765bfa8f699cfa8aef4d0371d35ab5d1) | feat(gaps): add offer engine and bob gaps offer | [bob-cli-t2.5](bob-cli-t2.5.md) | 2026-12-02 17:03:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.5][1] | Need the phase scope, design file, notes, and epic DECISIONS | 4 |
| read-by | [agent:bob-cli-t2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md

<!-- sase:referenced-by:end -->
