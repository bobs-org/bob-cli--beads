# Bead: bob-cli-n9 — macOS master CI exhausts its 45-minute job deadline compiling bob-obsidian

[Bead Pages](../README.md) / bob-cli-n9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-n7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md) · **Size:** large
**Created:** 2026-11-18 10:51:57 EST · **Closed:** 2026-11-18 18:08:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kl][1] | Pipe-drain portability also needs the macOS CI job to finish |
| related | [bead:bob-cli-n6][2] | Compile timeout withheld the macOS regression verdict for the symlink fix |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kl/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-n6/README.md

<!-- sase:links:end -->

## Description

On clean master 1f6cc7bedbeb6786202d9e003dad3b1cbccd4911, run 44308576558 / macOS job 134816454974 starts cargo test at 13:11:54Z, compiles bob-obsidian from 13:14:08Z, then cancels at 13:40:50Z near the 45-minute job deadline; no test verdict, presenter cases/cache save skipped. Linux, lint, and package pass. n7.2 records the same failure on snapshot run 44308634344, and closed epic mj reports earlier occurrences; do not infer all cancellations are timeouts. Diagnose compile/cache/resource cost and make macOS coverage finish reliably without dropping lint/test/presenter coverage, test budgets, or workloads. Distinct from l9/n6/kl correctness failures and from later ms.8.2 rustfmt blocker. n7 landing needs green macOS evidence; coordinate with its closeout tale rather than duplicate its fixture fix. Size large: infrastructure remediation needs diagnosis/planning; exact compile bottleneck unconfirmed. Same-type and broad searches, all 68 last-week tasks, and 15 active epics reveal no semantic duplicate or causal active epic.

---

\## CI failure

- **Node:** `.github/workflows/ci.yml::test(macos-latest)::Run tests`

Both clean master and the same-content precommit snapshot exhausted the job deadline during compilation, with no test output; this is CI infrastructure rather than a timing assertion. Job log and timestamps independently checked by n7 lander.

## Notes

[2026-11-18T23:08:49Z · bob-cli-n7.land--a] Resolved by exact-tree run 44408541155, snapshot 2dfbcb85d861f5f73ef6da8b059f7e6b25651ade: macOS job 135170175416 completed Run tests and Run archive-move presenter cases successfully. Job-level CARGO_PROFILE_TEST_DEBUG evaluates to 0 for matrix.os macos-latest. The job completed in 41m55s within its unchanged 45-minute deadline; no test, presenter, optimization, assertion, or overflow-check coverage was removed.

## References

- file:explicit:5633c7224fa64f51f01da38a

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-n9: macOS master CI exhausts its 45-minute job deadline compiling bob-obsidian [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-n7.land][1] | Confirm source task status for n7 landing verification | 1 |
| read-by | [agent:bob-cli-n7.land--a][1] | Check whether full tests and archive-move presenter can close under this green run | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md

<!-- sase:referenced-by:end -->
