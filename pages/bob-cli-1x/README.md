# Bead: bob-cli-1x — Document that agents must watch bob-mac-capture CI after every push

[Bead Pages](../README.md) / bob-cli-1x

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.065--3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.065.md) · **Size:** small
**Created:** 2026-09-07 17:48:16 EDT · **Closed:** 2026-11-05 19:55:38 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1u][1] | Linux CaptureCore test gap is the inverse of this macOS-only CI-watch convention |
| related | [bead:bob-cli-h7][2] | The process gap (pushing Mac code without watching macOS CI) that let these Go To failures land |
| related | [bead:bob-cli-ti][3] | Extends the existing instruction to watch exact-SHA Mac CI by defining when pre-landing verification survives a conflict-free rebase. |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1u/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h7/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ti/README.md

<!-- sase:links:end -->

## Description

\## Evidence

`plan:202609/fix_bob_mac_capture_ci.md` diagnosed five consecutive red `master` runs after `871eaed` (through `e5d7306` / run `34154292497`). Every run died in job `macOS 26 SwiftPM` step `Test`. Linux `swift build` stayed green because it never compiles those targets, so commits landed unwatched.

This implementation family then needed three CI iterations after the first compile fix, none of which a Linux host could have caught:

1. `33b89be` — file-scope fixture hoist; CI run `34163055815` still failed to compile because `XCTestCase.record` shadowed the helper.
2. `ef4611d` — rename to `applicationRecord`; CI run `34163503387` compiled 425 tests, then two `InstallRelauncherTests` failed because `URL.resolvingSymlinksInPath` does not equate `/var` and `/private/var` when later components are missing.
3. `cf73955` — fold `/private/{var,tmp,etc}` after resolution; CI run `34163916512` on `master` is green: https://github.com/bobs-org/bob-mac-capture/actions/runs/34163916512 (SHA `cf739555728f9915a80daeffbe2c04634b1fea3f`). Every required step succeeded, including `Install and reinstall`.

Current `sase.md` only describes capture-contract coordination for `bob-mac-capture`. It does not tell agents that the macOS-only targets have no local gate.

Related but not a duplicate: `bob-cli-1u` is a Linux `swift test` failure in CaptureCore while macOS CI is green — the inverse platform gap.

---

\## Memory update

- **Path:** `sase.md`

In the Repositories section, expand the `bob-mac-capture` linked-repo bullet so agents always see that GitHub Actions is the only type-check/test gate for the macOS-only targets. After any push to `bobs-org/bob-mac-capture`, they must watch CI to completion with `gh run watch --repo bobs-org/bob-mac-capture --exit-status` (via `/sase_monitor`) and keep iterating until a full run is green. Spell out that Linux `swift build` / `swift test` only confirm CaptureCore, because `BobMacCapture`, `BobMacCaptureInstallHelper`, and their tests are gated by `#if os(macOS)` and `Scripts/xcode-swift.sh` will not run without Apple developer tools.

## Notes

[2026-10-27T18:42:51Z · 14v] TRIAGE 2026-10-27: partly covered. bob-mac-capture AGENTS.md now says portable-check cannot type-check Sources/BobMacCapture* or the tests, that agents should compile a scratch copy on the mac, and that CI still runs the tests. It still never tells agents to watch macOS CI after a push. bob-cli 79b2859d added scripts/dev/macos-ci-check (docs/develop/ci.md), a scratch-branch precommit gate that also runs bob-mac-capture's macOS job (bob-cli-d4 cites precommit run 40533608326). The remaining guidance should point agents at that gate before landing, and at watching the post-push run.

[2026-11-06T00:55:38Z · bob-cli-h8.land] Done for both halves (decision mac_ci_repo_note=yes). bob-mac-capture AGENTS.md has '## After you push': run Scripts/macos-ci-check before landing Swift, and watch the exact-SHA macOS run to green with /sase_monitor (47fece2). The bob-cli sase.yml bob-mac-capture description carries the CI-watch sentence, regenerated into AGENTS.md/sase.md (20c58da9).

## +1 Evidence

> **+1** by `bob-cli-2v.land` · 2026-09-30 14:44:24 EDT
> **Observed since:** 2026-09-30 14:28:31 EDT
>
> Independent reproduction from bob-cli-2v.land (proposed by bob-cli-2v.3 note #2 and bob-cli-2v.5 notes #1-#2): bob-mac-capture commit e9865e6 (task-link picker, epic bob-cli-2v) was pushed to master without watching CI; run 36758703183 (macOS 26 SwiftPM) failed at step Test with a test-target compile error (TaskLinkPickerPresentationTests.swift:488/494, 'CapturePickerPresentation' has no member 'pullForwardLine'), so none of the new Swift tests ever ran. Both phases verified only 'just format-lint' and 'just build' over ssh on the mac tailnet host, whose Command Line Tools-only toolchain has no XCTest ('no such module XCTest' for every test target, identical on the clean base tree), and treated the red 'just test' as environmental instead of watching Actions. New fact for the memory update: the 'mac' tailnet host is not a test gate either, not just Linux. Impact: a red master was left behind and discovered only by the epic land agent.

> **+1** by `3u--1` · 2026-10-01 09:50:49 EDT
> **Observed since:** 2026-10-01 09:49:02 EDT
>
> Third instance of the same gap, Oct 2026: bob-mac-capture 1056569 (parked pomodoro links) applied a parked-caption branch to the start card whose TaskRow has no outcome, breaking the BobMacCapture target compile. Authored on a Linux host where the target never compiles; pushed without watching macOS CI, leaving master red (same pattern as fe5d1d5, 1c85058). Fixed by f8d530d; CI run 36870778255 green (lint/build/test/bundle/smoke/install all pass). Corroborates that the sase.md watch-CI convention from this bead is still unlanded and still needed.

> **+1** by `10p` · 2026-10-16 12:06:16 EDT
> **Observed since:** 2026-10-16 12:01:02 EDT
>
> Fourth instance of the unwatched macOS CI gap, Oct 2026: bob-mac-capture 6a7046e (feat saved-templates, phase bob-cli-8b.5) landed SettingsView.swift catch-as-BobClientError without import CaptureCore. Linux portable-check cannot type-check BobMacCapture; the phase note said the Mac host was offline. CI run 38923816910 failed the Build step with 'cannot find type BobClientError in scope' at SettingsView.swift:342. That Build failure went unnoticed because master Test had already been red since 2026-10-13 (last green 38424226217). This tale adds the missing import. Mac compile still unverified this turn (kellys-macbook-pro SSH timed out). Corroborates that the sase.md watch-CI convention from this bead is still unlanded and still needed.

> **+1** by `bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land` · 2026-10-27 10:42:55 EDT
> **Observed since:** 2026-10-27 09:45:42 EDT
>
> Batch-17 lander (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6), routing phase .1 PROPOSED FOLLOW-UP #1: the guidance this task asks for now has a packaged precommit gate to name. bob-cli 79b2859d scripts/dev/macos-ci-check and bob-mac-capture b8ca374 Scripts/macos-ci-check (byte-identical) snapshot the worktree onto a throwaway ci/precommit/<id> branch, wait for the exact-SHA run, print every macOS step, delete the branch, and exit 0 pass / 1 fail / 2 unrun. Live proofs: bob-cli run 40501382150 and bob-mac-capture run 40501379782 (phase .1), plus lander runs 40516192731 and 40519931954. The lander also fixed a settle race in which a completed run whose job still read in_progress was reported as exit 2. When memory is authorized, sase.md's bob-mac-capture bullet should tell Linux-launched agents to run the gate through /sase_monitor before landing Mac/AppKit work, still watch master CI after each push, and treat exit 2 as unverified, never as a pass. Docs: docs/develop/ci.md in both repos.

## References

- [plan:202609/fix\_bob\_mac\_capture\_ci.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/fix_bob_mac_capture_ci.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1x: Document that agents must watch bob-mac-capture CI after every push [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-41.2][1] | Need whether mac-capture CI watch covers AppKit tests | 1 |
| read-by | [agent:bob-cli-41.land][2] | Need whether plus-picker macOS follow-ups are already tracked | 1 |
| read-by | [agent:bob-cli-7d.4][3] | See if this tracks the mac-capture CI lint red on master | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land][4] | Candidate duplicate for macos-ci-check agent-guidance follow-up | 2 |
| read-by | [agent:bob-cli-an.6.land][5] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-h8.land][6] | Need scope and notes to close or triage after h8 phases | 3 |
| read-by | [agent:research.3b.grk][7] | Audited read of the ten ranked ready task beads before writing the impact report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-41.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-41.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7d.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md

<!-- sase:referenced-by:end -->
