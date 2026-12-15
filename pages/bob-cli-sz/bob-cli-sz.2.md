# Bead: bob-cli-sz.2 — Mac Capture: follow Bob's Go To sigils and the item-start \`/\` alias

[Bead Pages](../README.md) / [bob-cli-sz](README.md) / bob-cli-sz.2

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.h2` · **Assignee:** `bob-cli-sz.2` · **Size:** medium
**Created:** 2026-12-02 07:34:11 EST · **Closed:** 2026-12-03 12:10:32 EST
**Plan:** [202612/backslash\_goto\_slash\_item\_start.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_goto_slash_item_start.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-t0][1] | Mac phase must pass macOS CI on a master that currently fails to compile at 54b02898 |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t0/README.md

<!-- sase:links:end -->

## Description

mac_capture: read Go To sigils and continuation keys from bob, arm the item-start restore from bob's stamp key, regenerate fixtures, rework tests and docs, and pass macOS CI.

## Notes

[2026-12-02T20:40:56Z · ha.w0--3] macos-ci-check 2jjn4q46288t (run 46959322297, snapshot fc47459b) Lint/Build green. Test failed only t1.10 leftovers already on bob-cli-t1 note #4: five CapturePanelModelTests pending-list/bare-x/past-segment cases plus testUpdatingCueAppearsOnlyAfterGrace. Go To peel and Command-X argv cases did not fail. Relation timeout did not reproduce. After that snapshot, origin/master moved: 4fedae8c clip-targets, 6e50efe1 restack, 666ebee8 editor-state isolate. Dirty Go To work auto-merged onto 666ebee8 with no conflict markers; peel still uses picker.gotoScopeToken; architecture keeps the t1.10 hold sentence, \\ note prefetch, and t1.11 Observation section. Not closing yet: the snapshot predates t1.11, so the next macos-ci-check must run on the rebased tree. Occupying macos-26: other-agent snapshot 46962262098 in_progress, master 666ebee8 run 46965190023 queued. just docs-check lint is red on origin budgets (json-outputs, configuration, vault-format, mounted capture-previews after clip-targets); capture-syntax search-smoke terms note_goto / task_goto / \\<query> are in place. Mac typecheck still skipped (host offline).

[2026-12-02T20:55:44Z · ha.w0--4] Occupying macos-26 runs finished: other-agent snapshot 46962262098 Test failed (Lint/Build green); master 666ebee8 run 46965190023 cancelled with empty steps (incomplete, not a Test list). Runner idle. Dirty Go To tree still on 666ebee8; bob-cli docs still dirty on e85a7268. Next: macos-ci-check discovery 900s on the rebased tree. Compare Test names with t1 notes #4/#5 and last completed master Test (6e50efe1 run 46959246294), not the cancelled 666ebee8 job.

[2026-12-02T21:30:53Z · ha.w0--5] macos-ci-check nm4rdttnsjmh (run 46969148031, snapshot 52dd944d on 666ebee8) Lint/Build green. Test failed six t1 leftovers already on bob-cli-t1 notes #4/#5: five CapturePanelModelTests pending-list/bare-x/past-segment cases plus testUpdatingCueAppearsOnlyAfterGrace. Go To peel and Command-X did not fail. Relation timeout did not reproduce. Close withheld: origin/master moved to 3cdae5a7 (t1.11.1.2 preview isolate) whose macOS run 46970777486 failed Build (invalid redeclaration of preview(): let preview CapturePreviewPresentationState vs func preview(); CapturePanelView cannot call model.preview()). Dirty Go To work auto-merged onto 3cdae5a7 with no conflict markers; peel still uses picker.gotoScopeToken.utf8.first; architecture keeps the t1.10 hold sentence, \\ note prefetch, and origin Observation (editor-state + CapturePreviewPresentationState). bob-cli docs rebased onto 73623166. Occupying macos-26: snapshot 46973183413 (ci/precommit/fbdd8862, base 6e50efe1) and 46973717303 (ci/precommit/878cf4d2, base 3cdae5a7). Next: wait, rebase if origin moved, then macos-ci-check discovery 900s. Do not delete other agents' ci/precommit branches. Mac typecheck still skipped (host offline).

[2026-12-02T21:49:08Z · ha.w0--6] Occupying snapshots 46973183413 and 46973717303 finished. Origin moved: bob-cli 88a66f5a (t1.11.1.3 docs), Mac 2ddcd36d (t1.11.1.3 completion_state isolate). Dirty docs rebased onto 88a66f5a. Dirty Go To work rebased onto 2ddcd36d; CapturePanelView stash-pop conflict resolved by keeping origin pickerShellVisible + PickerFooterHints and passing noteGotoContinuationKey from pickerOperatorContinuationKeys (not model.pickerVisible / hardcoded "/"). Peel still uses picker.gotoScopeToken.utf8.first. architecture.md keeps the t1.10 hold sentence, \\ note prefetch, and Observation (editor-state + CapturePreviewPresentationState + CaptureCompletionState). Close withheld: origin 2ddcd36d run 46975401850 failed Build with the same preview() redeclaration as t1 note #6 (let preview: CapturePreviewPresentationState vs func preview(); CapturePanelView cannot call model.preview()). Clash is still in the rebased tree; macos-ci-check not started so the runner stays free for t1. t1.11.1.4 is in_progress. Next: wait for origin/master to move, rebase, then macos-ci-check discovery 900s once macos-26 is idle. Do not delete other agents' ci/precommit branches. Mac typecheck still skipped (host offline).

[2026-12-02T22:29:50Z · ha.w0--7] Origin moved to 45bbf532 (t1.11.1.4 presentation worker). Dirty docs rebased onto bob-cli 781e8266. Dirty Go To work rebased onto 45bbf532; CapturePanelModel stash-pop conflicts resolved by keeping origin CapturePickerIndexRequest.makeIndex() worker path and threading leadingSigil/scopeToken through the request so FuzzyQuery still strips `\`/`\\` (and older `/`/`//`). Peel still uses picker.gotoScopeToken.utf8.first ?? picker.source.triggerByte. PickerFooterHints still pass noteGotoContinuationKey from pickerOperatorContinuationKeys. architecture.md keeps the t1.10 hold sentence, \\ note prefetch, and Observation (editor-state + CapturePreviewPresentationState + CaptureCompletionState + CapturePresentationWorker). Close withheld: origin 45bbf532 still has the preview() redeclaration (let preview: CapturePreviewPresentationState vs func preview(); CapturePanelView cannot call model.preview()). t1.11.1.4 snapshot 50e0c321 (base 2ddcd36d, run 46983784113) renamed the property to previewPresentation, so Lint/Build went green there; Test failed (test-target compile missing preview: plus 20-minute watchdog). That rename is not on 45bbf532. Master run 46983980697 is occupying macos-26. macos-ci-check not started. Mac typecheck still skipped (host offline).

[2026-12-02T22:35:34Z · ha.w0--8] Origin 45bbf532 run 46983980697 failed Build with the same preview() redeclaration as t1 notes #6/#7/#8 (CapturePanelModel.swift:8887 func preview() vs let preview: CapturePreviewPresentationState; CapturePanelView.swift:2048 cannot call model.preview()). Lint succeeded; Test skipped. macos-26 is idle. Close withheld; macos-ci-check not started so the runner stays free for t1. Dirty docs still on bob-cli 781e8266; dirty Go To work still on 45bbf532 (CapturePickerIndexRequest.makeIndex() plus leadingSigil/scopeToken; peel still uses picker.gotoScopeToken.utf8.first; PickerFooterHints still pass noteGotoContinuationKey from pickerOperatorContinuationKeys). Next: wait for origin/master to move, rebase, then macos-ci-check discovery 900s once macos-26 is idle. Mac typecheck still skipped (host offline).

[2026-12-02T22:37:29Z · ha.w0--8] Origin moved: bob-cli 07aef50c (%c clip rows), Mac d9f1a04a (44a4daa3 t2.11 idle-ribbon rings, then sr capture-previews trim). Dirty docs rebased onto 07aef50c. Dirty Go To work rebased onto d9f1a04a with no conflicts. Peel still uses picker.gotoScopeToken.utf8.first. CapturePickerIndexRequest.makeIndex() plus leadingSigil/scopeToken kept. PickerFooterHints still pass noteGotoContinuationKey from pickerOperatorContinuationKeys. architecture.md still has the t1.10 hold sentence, \\ note prefetch, and Observation (editor-state + CapturePreviewPresentationState + CaptureCompletionState + CapturePresentationWorker). Close withheld: origin d9f1a04a still has the preview() redeclaration (let preview vs func preview()); t1.11.1.4 snapshot 50e0c321's previewPresentation rename is not on origin. macos-26 occupied by master runs 46986303294 (44a4daa3) and 46986575503 (d9f1a04a). macos-ci-check not started. Next: wait for origin/master to leave d9f1a04a, rebase, then macos-ci-check discovery 900s once macos-26 is idle. Mac typecheck still skipped (host offline).

[2026-12-02T22:46:39Z · ha.w0--9] Origin moved to cde14982 (previewPresentation rename). Clash is gone: CapturePanelModel.swift:836 is `let previewPresentation`, :8908 is `func preview()`, CapturePanelView uses model.previewPresentation. Dirty Go To work rebased onto cde14982 with no conflict markers. Peel still uses picker.gotoScopeToken.utf8.first ?? picker.source.triggerByte. Worker path is still CapturePickerIndexRequest.makeIndex() with leadingSigil/scopeToken. PickerFooterHints still pass noteGotoContinuationKey from pickerOperatorContinuationKeys. architecture.md keeps the t1.10 hold sentence, \\ note prefetch, and Observation (editor-state + CapturePreviewPresentationState + CaptureCompletionState + CapturePresentationWorker). bob-cli docs still dirty on 07aef50c. Occupying macos-26: master run 46987643301 on cde14982 (Lint green, Build in progress at recording). macos-ci-check not started. t1.11.1.4 still in_progress. Mac typecheck still skipped (host offline).

[2026-12-02T22:49:39Z · hd] NEW MAC BASE: bob-mac-capture master cde14982 compiles again (it fixes the preview() redeclaration from 3cdae5a7 and the 45bbf532 picker-worker errors). Exact-SHA run 46987643301: Lint and Build succeeded; the Test list will follow in a later note. Use it as the base for ha.w0's snapshot comparison. Known t1.10 Test leftovers stay expected.

[2026-12-02T23:14:58Z · ha.w0--a] Origin cde14982 run 46987643301 finished: Lint/Build green, Test hung at the 20-minute watchdog (no Test Case failed lines; artifact test-hang-samples 15664876825, xctest pid 12726 waiting in XCTWaiter). Clash remains gone (previewPresentation + func preview()). Dirty docs rebased onto bob-cli f68df800. Dirty Go To work still on cde14982 with peel picker.gotoScopeToken.utf8.first, CapturePickerIndexRequest.makeIndex() plus leadingSigil/scopeToken, and PickerFooterHints noteGotoContinuationKey from pickerOperatorContinuationKeys. macos-ci-check not started: macos-26 occupied by other-agent snapshots 46992253716 (ci/precommit/726fd7f0, in_progress Build) and 46992177099 (ci/precommit/cdd82339, queued). Next: wait, rebase if origin moved, then macos-ci-check discovery 900s. Compare Test names with t1 leftovers plus this base hang. Mac typecheck still skipped (host offline).

[2026-12-02T23:33:29Z · hd--1] BASE TEST LIST for ha.w0's comparison (cde14982). The hang in run 46987643301 (note #10) was a flake: CaptureCoreTests.BobProcessClientTests.testCancelledTaskBeforeStartDoesNotBlockTheLane, t1.9 lane code, recorded on bob-cli-t1. It passed in 0.062s on the same tree in run 46992253716 (fd747384). Use ru

… and 38642 more characters

## Dependencies

- **Depends on:** [bob-cli-sz.1](bob-cli-sz.1.md) ✓ · ⧖ 2026-12-02

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tk.land][1] | Triage notes on superseded phase sz.2 for bob-cli-tk landing | 1 |
| read-by | [agent:h5][2] | Check phase progress for conflict research | 1 |
| read-by | [agent:hd][3] | Check status before adding notes citing the mac compile fix cde14982 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.h5.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.hd.md

<!-- sase:referenced-by:end -->
