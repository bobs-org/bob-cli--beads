# Bead: bob-cli-d6 — store\_snapshot\_create\_records\_note\_snapshot\_route fails on hosts missing titlesec.sty because it skips only on absent pandoc/xelatex

[Bead Pages](../README.md) / bob-cli-d6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-d3.land` · **Size:** small
**Created:** 2026-10-27 13:54:47 EDT · **Closed:** 2026-10-27 16:23:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-87][1] | Snapshot epic that introduced the titlesec-dependent note print profile |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-87/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `highlights::store_gaps::store_snapshot_create_records_note_snapshot_route (tests/cli/highlights/store_gaps.rs)`

Deterministic, not intermittent. On apollo `kpsewhich titlesec.sty` exits 1 (titlesec is not installed in that TeX Live), and the note-snapshot print profile (`src/native/highlights_ref/note_snapshot/note.tex`, `profile.rs`) requires titlesec. The test only gates on `pandoc --version` and `xelatex --version` (tests/cli/highlights/store_gaps.rs:201-213), so it runs a real xelatex snapshot render and fails. bob-cli-d3.2 and bob-cli-d3.3 each reproduced it on their epic trees and on the clean base tree (identical failure), so the bob-cli-d3 epic did not cause it.

Fix (root cause known): gate this test like the vault-note real-render tests in tests/cli/highlights/create.rs, which call `skip_if_missing_note_profile_packages(vault)` (it reads the `latex_packages:` row from `bob highlights doctor`, which runs kpsewhich over the note profile's declared package list). Move that helper into a shared test-support module and call it from `store_snapshot_create_records_note_snapshot_route` (and any other snapshot real-render test that lacks it).

## Notes

[2026-10-27T20:23:01Z · bob-cli-d7.land] Shared gate d208c595 verified on athena at f00854be+predicate repair: gate unit test support::note_profile_package_skip_reports_missing_packages passes; store_snapshot_create_records_note_snapshot_route renders for real in 7.52s with packages installed (no skip, pass); kpsewhich-exit-1 shim with xelatex wrapper keeps pandoc/xelatex available and proves the skip path in 0.26s with missing-package message listing fvextra..xurl including titlesec.sty. Full cargo test --no-fail-fast passes (3759 lib + 2306 cli, 0 failed). Ready, no force.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-d6: store_snapshot_create_records_note_snapshot_route fails on hosts missing titlesec.sty because it skips only on absent pandoc/xelatex [closed]"]
```
