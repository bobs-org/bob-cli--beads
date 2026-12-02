# Bead: bob-cli-sr.5.1.5 — Activate grammar 41 and verify the complete public contract

[Bead Pages](../README.md) / [bob-cli-sr.5.1](bob-cli-sr.5.1.md) / bob-cli-sr.5.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-sr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.md) · **Assignee:** `bob-cli-sr.5.1.5` · **Size:** medium
**Created:** 2026-12-01 14:36:27 EST · **Closed:** 2026-12-02 00:47:34 EST
**Plan:** [202612/capture\_clip\_grammar\_41.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_grammar_41.md)

## Description

clip-grammar-cutover: remove the grammar-40 ownership adapter, make percent-c Content scoped, enable line-owned sites and slots, and bump grammar 40 to 41 in one feat(capture)! commit. Complete the four-surface fixture corpus and update the help and docs. Preserve the outer epic's later-phase refusals and run all required gates.

## Notes

[2026-12-02T05:47:11Z · bob-cli-sr.5.1.5] PROPOSED FOLLOW-UP: unify toggle and existing-snooze parse-vs-execute refusal codes — explicit-toggle dry-run returns an uncoded usage error while capture-parse reports unsupported_explicit_toggle, and existing-snooze parses as invalid_pomodoro_link but executes as invalid_snooze; corpus pins agreement-to-refuse only (permanent.rs) until the codes unify

[2026-12-02T05:47:34Z · bob-cli-sr.5.1.5] Cutover complete, all gates green. Removed the grammar-40 ownership adapter (ClipOwnershipMode/adapt fns), scoped %c to DirectiveScope::Content, made public parsing line-owned, bumped GRAMMAR_REVISION 40->41 with explanatory comment. capture-parse stamps per-site anchors; completion keeps Clip first in Item group with the commit sentence. Editor agreement added: per-site refusal pass (empty_requirement/slot_with_children/task_minting_slot/list_header via shared copy) plus clip-bearing drawer acceptance, resolving 5.1.3 note #1. Corpus: 29 rows, per-site menu probing, parse-anchors==clips[] anchors, code equality on grammar rows, sentinel untouched; multi-site %c+%c3 reads-once/newest-first, --no-clip per-site not_read + refusal, forced --clip no parent invention, fan-out per-target sites, regression rows. Gates: fmt/clippy(0 errors)/docs-check/docs-gen clean; lib 8694 pass; cli capture 2292 pass; all other binaries green; doctests n/a. Only failures are 12 pre-existing pomodoro-config env failures reproduced byte-identically on the clean base (tracked in 5.1.4 note #1); toggle/snooze code divergence recorded as follow-up on this bead. No Cargo.toml/CHANGELOG edits. Tree left uncommitted for landing.

## Dependencies

- **Depends on:** [bob-cli-sr.5.1.4](bob-cli-sr.5.1.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.5.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.5/README.md) | [bob-cli-sr.5.1.5](bob-cli-sr.5.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`52db8a3`](https://github.com/bobs-org/bob-cli/commit/52db8a37207ca1d9009cd3c49d8be01e6b29b40f) | feat(capture)!: activate line-owned clipboard capture in grammar 41 | [bob-cli-sr.5.1.5](bob-cli-sr.5.1.5.md) | 2026-12-02 00:49:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.5.1.5][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.5/README.md

<!-- sase:referenced-by:end -->
