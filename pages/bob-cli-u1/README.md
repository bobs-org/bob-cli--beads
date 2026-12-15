# Bead: bob-cli-u1 — callouts::filter\_github\_alert\_semantics receives another test's warning output in full suite

[Bead Pages](../README.md) / bob-cli-u1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-tu.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md) · **Size:** large
**Created:** 2026-12-03 17:55:56 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-s6][1] | Related full-suite Pandoc flake, but different failing node and no established common root cause |
| related | [bead:bob-cli-tt][2] | Closed epic introduced the callout test and helper in 4f48b769 |
| related | [bead:bob-cli-u0][3] | Adjacent rendering tests; u0 covers deterministic stale goldens rather than this flake |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s6/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tt/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u0/README.md

<!-- sase:links:end -->

## Description

Found by bob-cli-tu lander while verifying the stamped-record epic on clean 5249f187ce44398cff0a787c2ac0d41c0f97e8b0. ToolRun 17462ffa785d5e8538e358345d2eae29 (just check, 16 libtest threads) failed native::highlights_ref::callouts::tests::filter_github_alert_semantics at callouts.rs:517: the caution/Care input received a BobCallout Amber/warning with title Watch out, matching the concurrent filter_default_uppercase_and_acronym_titles test. Running the exact same compiled test binary with this one exact test immediately passed (0.05 s), without source changes. Observed one failure in one full suite and 0/1 isolated failures; long-run rate unknown. Investigate cross-test input/output isolation (unique temporary directory construction and process/environment overrides) without weakening the semantic assertion. Root cause is not yet established, so size large intentionally routes through diagnosis/planning. Test/helper introduced by 4f48b769 (closed bob-cli-tt.1), predating stamped notes. The active note-snapshot/album epics did not introduce this helper. Searches across ci/flake/all task types, full one-week task sweep and active epic review found no duplicate. bob-cli-s6 is a different Mermaid AST failure with no established shared root cause; bob-cli-u0 is deterministic stale goldens.

---

\## Flake report

- **Test:** `native::highlights_ref::callouts::tests::filter_github_alert_semantics`
- **Repro:** `just check; cargo test --lib native::highlights_ref::callouts::tests::filter_github_alert_semantics -- --exact`

Full-suite failure 1/1 on 5249f187 (ToolRun 17462ffa785d5e8538e358345d2eae29); isolated same-binary rerun passes 1/1 without source changes. Expected caution/Care, got warning/Watch out from a sibling test. Serial reproduction 0/1. Long-run rate and root cause unknown.

## +1 Evidence

> **+1** by `bob-cli-ud.1--2` · 2026-12-04 10:46:38 EST
> **Observed since:** 2026-12-04 10:41:54 EST
>
> Independent full-suite just check on bob-cli-ud.1 tree (ToolRun 9d8543299c646527b04ba26fd409d8dd, monitor ra8y7s5rdcj0). filter_default_uppercase_and_acronym_titles expected Amber/warning Watch out and received Blue/note Folded from concurrent filter_fold_and_meta_are_ignored. Reverse of the original observation (github-alert test received Watch out). Helper named temp dirs bob-callouts-{pid}-{unix_nanos}; same-process libtest threads can share a nanosecond and overwrite source.md. Candidate isolation: tempfile::tempdir() in pandoc_latex_with_reader so landing can proceed.
>
> **References:** file:explicit:3f3e219d8d735058501a56d4

## References

- file:explicit:11e1806994132cab9e8cda1d
- file:explicit:3f3e219d8d735058501a56d4

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u1: callouts::filter_github_alert_semantics receives another test's warning output in full suite [ready]"]
```
