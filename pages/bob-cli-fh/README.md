# Bead: bob-cli-fh — Clippy needless\_return in task\_theme.rs blocks just check on d712168f

[Bead Pages](../README.md) / bob-cli-fh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fb.2.1.land--1` · **Size:** small
**Created:** 2026-11-01 21:07:46 EST · **Closed:** 2026-11-05 19:55:28 EST

## Description

\## CI failure

- **Node:** `cargo clippy -p bob-obsidian --lib (needless_return in src/native/capture/task_theme.rs:706,709,735,748,758,760)`

`just check` fails on clean d712168f (fe.2 merge landing) with 6 deny `clippy::needless_return` errors in `src/native/capture/task_theme.rs` (lines 706,709,735,748,758,760, e.g. `return Ok(None)`). `cargo clippy -p bob-obsidian --lib` on stashed clean tree reports 6 occurrences; with fb.2.1 repairs applied the count is identical. Not caused by fb.2.1 repairs (that tree touches output.rs, pomodoro_close.rs, successors.rs, scan.rs, keep_moving tests, docs, not task_theme.rs). Fix is to remove the `return` per clippy suggestion.

Repro: `git stash push --include-untracked`, `cargo clippy -p bob-obsidian --lib 2>&1 | grep -c "unneeded.*return"` → 6, `git stash pop`.

---

\## CI failure

- **Node:** `cargo clippy -p bob-obsidian --lib`

Reproduced on clean d712168f with repairs stashed (6 occurrences); identical with repairs applied; deterministic clippy deny, not intermittent

## Notes

[2026-11-02T05:48:40Z · bob-cli-fk.land] Observed during the bob-cli-fk landing: just check on master 37e68c09 (plus the landing's one-line agenda compile fix) passes cargo fmt --check and the gated cargo clippy --workspace --all-targets --all-features, so the task_theme.rs needless_return no longer reproduces; this task may already be resolved.

[2026-11-06T00:55:28Z · bob-cli-h8.land] No longer reproduces: the h8 land agent's just check on master 723af324 passes cargo fmt and the strict clippy gate. task_theme.rs shows only allowed result_large_err/too_many_arguments warnings and no needless_return.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fh: Clippy needless_return in task_theme.rs blocks just check on d712168f [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-fb.2.1.land--1][1] | Need new CI task id for close note | 1 |
| read-by | [agent:bob-cli-fl.1--5][2] | Verify the existing beads cited by the phase's baseline lint follow-up | 1 |
| read-by | [agent:bob-cli-h3.land--1][3] | Compare the present rustfmt gate failure with existing CI failure reports before deciding whether it is a duplicate | 1 |
| read-by | [agent:bob-cli-h8.12--3][4] | Need to determine whether this existing Clippy follow-up tracks the same clean-HEAD errors | 1 |
| read-by | [agent:bob-cli-h8.land][5] | Verify close results | 2 |
| read-by | [agent:research.3b.mus][6] | research top beads needs high-impact CI and correctness bead details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fb.2.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fl.1.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h3.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.12.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
