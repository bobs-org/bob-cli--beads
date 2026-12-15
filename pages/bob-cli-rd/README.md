# Bead: bob-cli-rd — chezmoi clipboard SIGINT test inherits an ignored signal and fails CI

[Bead Pages](../README.md) / bob-cli-rd

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-r8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md) · **Size:** small
**Created:** 2026-11-27 15:20:27 EST · **Closed:** 2026-11-27 15:51:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-id][1] | The corrected poseidon tests pass; this independent pre-existing signal failure is the remaining red test in the same CI run |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-id/README.md

<!-- sase:links:end -->

## Description

CI run https://github.com/bbugyi200/dotfiles/actions/runs/46047534127 on 662569a34eb9209baa03e4cc50d32356ee2c7a08 passed lint and all repaired poseidon cases, but ssh_clip_doctor_test.sh::test_sigint_restores_once_and_stops_writes expected exit 130 and got 0. Prior CI run 45910998866 on d4cb694cc250b35f6b222ab8ad49f895d9c35463 has the same failure; r8 changes neither this test nor executable_ssh_clip_doctor. Local bashunit 0.36 passes normally, but launching that same focused test after Python signal.signal(signal.SIGINT, signal.SIG_IGN) reproduces exactly. CI installs bashunit 0.53.0; inherited SIGINT disposition is a demonstrated cause, but its precise CI entry point still needs confirmation. In tests/bash/ssh_clip_doctor_test.sh run_doctor starts bash directly; Bash cannot restore a signal ignored at entry. Isolate the child signal disposition explicitly at the test boundary; preserve all clipboard restoration and no-more-writes assertions. Verify both ordinary and inherited-ignored focused tests, full just test-bash, and exact-SHA CI. No production clipboard-policy change without evidence.

---

\## CI failure

- **Node:** `tests/bash/ssh_clip_doctor_test.sh::test_sigint_restores_once_and_stops_writes`

Two successive CI SHAs fail identically. Local ordinary execution passes, but the same unchanged tree deterministically fails with SIGINT inherited as SIG_IGN; this is environment-sensitive signal handling rather than timing noise.

## Notes

[2026-11-27T20:51:22Z · bob-cli-re.1] Fixed tests/bash/ssh_clip_doctor_test.sh::run_doctor to reset inherited SIGINT to SIG_DFL via the system Python exec wrapper before launching Bash. Verified focused test normally and from a parent with SIGINT=SIG_IGN, all 32 clipboard tests, and just test-bash (635 tests, 3141 assertions); git diff --check passes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rd: chezmoi clipboard SIGINT test inherits an ignored signal and fails CI [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-re.land][1] | Confirm close evidence for epic landing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-re.land/README.md

<!-- sase:referenced-by:end -->
