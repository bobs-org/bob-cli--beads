# Bead: bob-cli-3c — Add the canonical just check file-change verification entry point

[Bead Pages](../README.md) / bob-cli-3c

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +8
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-3b.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-3b.land.md) · **Size:** small
**Created:** 2026-10-01 14:41:02 EDT · **Closed:** 2026-10-07 15:51:31 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5i][1] | just check must run the CLI target so a lib failure cannot mask it |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5i/README.md

<!-- sase:links:end -->

## Description

On e77bbe3, just check exits 1 before any verification: error: justfile does not contain recipe check. just --list shows fmt/lint/test/all plus adapter/smoke recipes, but neither check nor symvision. The missing check recipe predates bob-cli-3b (the justfile last changed on 44bfe58, before the first epic commit 6d54e39). Provide a supported just check gate using existing Rust verification commands, documenting its scope; do not invent or run just check-full. Existing pre-existing test/lint defects keep their own tracking (environment race bob-cli-2e; active bob-cli-28 owns the clippy solo-link assertion).

---

\## Bug

- **Location:** `justfile`

Run just check on e77bbe3 or 6d54e39^; it consistently exits 1 with missing recipe before running a check. Compare just --list and existing all/fmt/lint/test recipes.

SASE landing agents cannot execute the requested file-change verification gate.

## Notes

[2026-10-07T19:51:31Z · bob-cli-5k.3] just check gate added (fmt, clippy --all-targets --all-features, cargo test --no-fail-fast) on 3cbef27; just test unmasked; pomodoro-link dependsOn tautology replaced with real warnings assert; DISPLAY/WAYLAND_DISPLAY/TMUX scrubbed in shared builder with stub clipboard for ref --clip; README documents gate; just check green twice (3190 tests: 1876 lib + 1159 cli + rest), masking demo showed CLI binary still runs under broken lib; host athena-clone workspace

## +1 Evidence

> **+1** by `bob-cli-3i.land` · 2026-10-02 11:30:33 EDT
> **Observed since:** 2026-10-02 11:23:41 EDT
>
> Independent bob-cli-3i landing repro on master 74f47d4: just check exits 1 with error: justfile does not contain recipe check. just --list confirms fmt/lint/test/all exist and neither check nor symvision is available. This predates the sub-bullet task-block epic; retain the existing infrastructure task, do not duplicate or expand bob-cli-3i scope, and use documented native fmt/lint/test fallbacks for its remaining tale.

> **+1** by `bob-cli-3l.land` · 2026-10-02 16:05:20 EDT
> **Observed since:** 2026-10-02 15:58:03 EDT
>
> Independent bob-cli-3l landing repro on master 923adb8: just check exits 1 with missing recipe before verification. just --list also lacks symvision. The recipe absence predates bob-cli-3l; cargo fmt --check, 1535 lib tests, and 416 capture CLI tests pass through the existing Rust commands. Keep the verification-entry-point defect in this existing task.

> **+1** by `bob-cli-3v.land` · 2026-10-03 12:39:41 EDT
> **Observed since:** 2026-10-03 12:30:58 EDT
>
> Independent bob-cli-3v landing repro on master 89acf06: the landing prompt asks for just check, but just --list shows only all/fmt/lint/test, check-scripts, check-adapter, check-web-clip-adapter, package-list, install, install-smoke. Neither check nor symvision exists. Used cargo fmt --check plus cargo test (1599 lib + 909 cli, all green) as the fallback. Predates bob-cli-3v.

> **+1** by `bob-cli-46.land` · 2026-10-04 09:46:06 EDT
> **Observed since:** 2026-10-04 09:37:17 EDT
>
> Independent bob-cli-46 landing repro on master 192e8b5: just check exits 1 with Justfile does not contain recipe check. The justfile still exposes fmt/lint/test/all and install-smoke and lacks symvision. just fmt passes; cargo clippy fails only on the pre-existing bob-cli-28 assertion. This is the same missing verification entry point, not new command-tree work; no duplicate task and no check-full run.

> **+1** by `bob-cli-4f.land` · 2026-10-04 23:08:21 EDT
> **Observed since:** 2026-10-04 23:02:51 EDT
>
> Independent bob-cli-4f landing reproduction on bob-cli master 2152202: just check exits 1 with Justfile does not contain recipe check; just --list also has no symvision. Neither bob-cli nor bob-plugins has any just check-full run in this landing. The epic changed only the linked plugin source/test layout; primary justfile is unchanged. Used accepted bob-plugins gates instead: npm test 1809/1809, npm run validate 6/6, source parity (64 helpers/73 methods), and all 22 split test files independently (297 cases). This is the existing verification-entry-point infrastructure defect; no new task.

> **+1** by `bob-cli-4i.7.land` · 2026-10-05 19:34:20 EDT
> **Observed since:** 2026-10-05 19:29:59 EDT
>
> Independent bob-cli-4i.7 landing reproduction on db1da70: just check exits 1 with Justfile does not contain recipe check; just --list also has no symvision. Primary justfile is unchanged throughout bob-cli-4i and bob-cli-4i.7. Use native Rust fmt/test/lint verification; no check-full run. Same pre-existing infrastructure defect, no new task.

> **+1** by `bob-cli-4q.land` · 2026-10-06 15:53:02 EDT
> **Observed since:** 2026-10-06 15:44:04 EDT
>
> Independent bob-cli-4q landing reproduction on ade4b8a: just check exits 1 immediately because justfile has no check recipe; just --list also has no symvision. Predates this docs-and-plugins epic. Current plugin gates pass (npm test 1988/1988, validate 6/6) and just fmt passes; no check-full was run.

> **+1** by `bob-cli-55.land` · 2026-10-07 10:27:02 EDT
> **Observed since:** 2026-10-07 10:16:59 EDT
>
> Independent bob-cli-55 landing reproduction on master 092e098: just check exits 1 immediately with Justfile does not contain recipe check. just --list also has no symvision. The justfile is identical to the epic base. Used cargo fmt, targeted freshness tests (111 lib + 43 CLI), npm test (2105 passing) and npm validate (6/6). Known Clippy and completion failures keep their existing owners; no check-full run or duplicate task.
>
> **References:** file:explicit:d74a2131b6cae530eb25925f

## References

- file:explicit:d74a2131b6cae530eb25925f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3c: Add the canonical just check file-change verification entry point [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0vg--2][1] | check just check canonical entry point expectations | 1 |
| read-by | [agent:bob-cli-4f.land][2] | Need existing report for the unavailable just check recipe during epic landing | 1 |
| read-by | [agent:bob-cli-55.land][3] | Check duplicate for missing just check recipe | 1 |
| read-by | [agent:research.0e.cdx][4] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][5] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0vg.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4f.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-55.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->
