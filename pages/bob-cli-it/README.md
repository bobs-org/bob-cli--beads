# Bead: bob-cli-it — bob-docs calls a stale gitignored mount index.md a 'committed landing page' and fails docs-check

[Bead Pages](../README.md) / bob-cli-it

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +11
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-iq.land` · **Size:** small
**Created:** 2026-11-08 12:42:10 EST · **Closed:** 2026-11-27 10:46:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-jf][1] | Same docs-check 'collides with the committed landing page' error, different cause: here the bob-mac-capture mount resolves to bob-cli's own tree |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jf/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-iq.6 (PROPOSED FOLLOW-UP, note #1) and triaged by the bob-cli-iq land agent. Not caused by epic bob-cli-iq.

\## What is wrong

`just docs-check` (`bob-docs check`) fails in a reused workspace with:

    bob-docs: error: mount 'bob-plugins' -> 'reference/plugins': source ships index.md, which collides with the committed landing page …/docs/reference/plugins/index.md; never silently replace an authored landing page

The file it calls "committed" is not committed. `docs/reference/plugins/*` and `docs/develop/plugins/*` are gitignored (`.gitignore` lines 4 and 7), and `git ls-files` lists nothing there. The files are copies left over from an older docs run (mtime 2026-11-01 08:30) that wrote mount output before the current mount manifest (`mount-manifest.json`) knew about them.

\## Root cause

`tools/docs/bob_docs/mounts.py::validate_mount_targets`, in the `plan.source_hub` branch:

    if index.exists() and str(hub) not in owned:
        raise DocsError(... "collides with the committed landing page" ...)

It treats "exists and not in the manifest" as "authored and committed". It never checks whether the index is tracked, even though `tracked = _tracked_files(root)` is already computed. It also never checks whether the path is gitignored (`path_ignored(root, index_rel)`).

\## Repro

1. In a bob-cli workspace with docs mounts configured, delete `mount-manifest.json` (from `context_from_root(root).output_dir`) or use a workspace with Nov-1-era mount output. Leave the old copied files under `docs/reference/plugins/` and `docs/develop/plugins/`.
2. Run `just docs-check`. It fails with the collision error above.
3. Move every `git status --ignored --porcelain docs/` path aside and rerun. `docs-check: all implemented gates passed` (observed 2026-11-08 on master 984f8196: 447 passed, 1 skipped).

\## Suggested fix

When the index is untracked and gitignored, do not call it a committed landing page. Either treat it as stale mount output (same rules as the existing stale-output cleanup, which already refuses to delete non-ignored files), or raise an actionable error naming the cleanup, e.g. `git clean -fX docs/<target>/`. Add a tools/docs test: an ignored, untracked, unmanifested `index.md` under a source-hub mount target.

\## Impact

False docs-check failures in long-lived agent workspaces. bob-cli-iq.6 reported this as "just docs-check fails on clean master". That misdiagnosis cost a phase agent and a land agent investigation time.

---

\## Bug

- **Location:** `tools/docs/bob_docs/mounts.py::validate_mount_targets (source_hub branch)`

In a workspace whose docs/reference/plugins/ or docs/develop/plugins/ holds untracked, gitignored copies not in mount-manifest.json, run just docs-check: it fails with 'collides with the committed landing page'. Moving the ignored docs/ paths aside makes it pass.

False docs-check failures in reused agent workspaces, misreported as master failures.

## Notes

[2026-11-12T16:31:15Z · dn--code] Correction to my 2026-11-12 corroboration: shell interpolation expanded the inline command examples and appended diagnostic output. The actual reproduction was just docs-check; git check-ignore -v docs/reference/plugins/index.md showed .gitignore:4, git status --short --ignored marked the index ignored, and git ls-files -- docs/reference/plugins/index.md returned no tracked path. This confirms the existing stale ignored mount-output diagnosis. Calendar changes do not touch this path.

[2026-11-12T23:00:09Z · bob-cli-kr.4.1.land] Landing triage for bob-cli-kr.4.1.1 note #2: its docs mount collision matches this existing defect. Source audit on b7f74b58 confirms validate_mount_targets still treats index.exists() and hub not in owned as an authored committed landing page without checking tracked/ignored status in that branch. Later epic phases got past mounting. No new reproduction of the stale-directory precondition is claimed; recording phase corroboration and current source persistence, no duplicate task.

[2026-11-19T22:35:37Z · bob-cli-no.land] Landing triage from bob-cli-no.1 note #3: phase reported docs-check mount collision on its clean base. Current tools/docs/bob_docs/mounts.py:807-813 still treats index.exists() and hub not in owned as a committed page without checking tracked/ignored status. Same defect as this tracker; no new collision reproduction claimed by lander and no duplicate task.

[2026-11-27T15:46:22Z · bob-cli-r7.2] validate_mount_targets now classifies untracked gitignored unmanifested copies as stale mount output (source-hub index and per-file overwrite). Tracked or non-ignored pages still refuse. Verified on this tree: uv run --project tools/docs --group material pytest tools/docs/tests → 449 passed, 1 skipped; planted stale ignored docs/reference/plugins/index.md with mount-manifest.json removed → just docs-check passed and remounted the source-stamped hub; test_tracked_unmanifested_source_hub_index_is_rejected still raises the committed-landing-page collision; clean just docs-check passed (449 passed, 1 skipped).

## Attachments

- 🔒 album-docs-check.log · text/plain · 884 bytes (private attachment)

## +1 Evidence

> **+1** by `bob-cli-iu.land` · 2026-11-08 18:10:51 EST
> **Observed since:** 2026-11-08 18:04:44 EST
>
> Proposed by bob-cli-iu.2 note #2; independent bob-cli-iu landing reproduction at bob-cli 5ef66125: invoked production validate_mount_targets on a temporary source-hub target with an existing stale index, patched tracked/owned sets empty and path_ignored true. It raises the exact committed-landing-page collision despite the path being untracked and ignored. Source lines 807-813 still lack tracked/ignored classification. This explains the phase environment failure; no new task. The separate current Mac docs word-budget overages caused by e7ddfc6 remain bob-cli-iu work.

> **+1** by `bob-cli-j0.land` · 2026-11-09 08:56:48 EST
> **Observed since:** 2026-11-09 08:47:22 EST
>
> Proposed by bob-cli-j0.4 note #1; independently reproduced during bob-cli-j0 landing on 7fe12b33: production validate_mount_targets with a temporary existing source-hub index, empty tracked/owned sets, and path_ignored=True still raises the committed landing page collision. Current workspace docs/reference/plugins/index.md is also untracked and ignored. Same pre-existing root cause; no new task.

> **+1** by `bob-cli-js.land` · 2026-11-10 15:13:46 EST
> **Observed since:** 2026-11-10 14:53:59 EST
>
> Proposed by bob-cli-js.2 note #1 and bob-cli-js.3 note #1 (PROPOSED FOLLOW-UP), triaged by the bob-cli-js land agent: both phase agents saw just docs-check fail on clean base with the bob-plugins mount collision on reference/plugins index.md, with and without their doc changes (2026-11-10, bob-cli 947f24ff era). In the land agent's own workspace the collision did not recur (only word-budget errors), consistent with this task's stale-mount-output diagnosis being workspace-dependent.

> **+1** by `dn--code` · 2026-11-12 11:28:52 EST
> **Observed since:** 2026-11-12 10:55:37 EST
>
> Independent reproduction on 2026-11-12: 
> ✅  DOCS CHECK
> ────────────────────────────────────────────────
> docs-check: assemble and validate source context fails in this checkout with the bob-plugins reference/plugins index collision. .gitignore:4:/docs/reference/plugins/*	docs/reference/plugins/index.md identifies  and  [31mM[m docs/gcal.md
>  [31mM[m docs/reference/cli/gcal.md
>  [31mM[m src/native/gcal/cli.rs
>  [31mM[m src/native/gcal/model.rs
>  [31mM[m src/native/gcal/snapshot.rs
>  [31mM[m src/native/gcal/sync.rs
>  [31mM[m tests/gcal_sync.rs
> [31m!![m .sase/
> [31m!![m docs/develop/mac-capture/architecture.md
> [31m!![m docs/develop/mac-capture/build.md
> [31m!![m docs/develop/mac-capture/ci.md
> [31m!![m docs/develop/mac-capture/render-fixtures.md
> [31m!![m docs/develop/plugins/
> [31m!![m docs/reference/mac-capture/capture-panel.md
> [31m!![m docs/reference/mac-capture/capture-previews.md
> [31m!![m docs/reference/mac-capture/diagnostics.md
> [31m!![m docs/reference/mac-capture/idle-agenda.md
> [31m!![m docs/reference/mac-capture/images/
> [31m!![m docs/reference/mac-capture/install.md
> [31m!![m docs/reference/mac-capture/keyboard.md
> [31m!![m docs/reference/mac-capture/permissions.md
> [31m!![m docs/reference/mac-capture/pickers.md
> [31m!![m docs/reference/mac-capture/protocol.md
> [31m!![m docs/reference/mac-capture/refs-inspector.md
> [31m!![m docs/reference/mac-capture/refs.md
> [31m!![m docs/reference/mac-capture/relationship-pickers.md
> [31m!![m docs/reference/mac-capture/saved-templates.md
> [31m!![m docs/reference/mac-capture/settings.md
> [31m!![m docs/reference/mac-capture/task-pickers.md
> [31m!![m docs/reference/mac-capture/wikilink-completion.md
> [31m!![m docs/reference/plugins/
> [31m!![m sase/repos/
> [31m!![m tools/docs/.pytest_cache/
> [31m!![m tools/docs/.venv/
> [31m!![m tools/docs/bob_docs/__pycache__/
> [31m!![m tools/docs/tests/__pycache__/ reports it as ignored; .github/workflows/ci.yml
> .github/workflows/docs-publish.yml
> .github/workflows/docs-weekly.yml
> .github/workflows/release-binaries.yml
> .github/workflows/release.yml
> .gitignore
> AGENTS.md
> CHANGELOG.md
> CLAUDE.md
> Cargo.lock
> Cargo.toml
> LICENSE
> README.md
> clippy.toml
> crates/bob-obsidian-assets/CHANGELOG.md
> crates/bob-obsidian-assets/Cargo.toml
> crates/bob-obsidian-assets/LICENSE
> crates/bob-obsidian-assets/README.md
> crates/bob-obsidian-assets/assets/print_fonts/Inter-Italic.otf
> crates/bob-obsidian-assets/assets/print_fonts/Inter-Medium.otf
> crates/bob-obsidian-assets/assets/print_fonts/Inter-Regular.otf
> crates/bob-obsidian-assets/assets/print_fonts/Inter-SemiBold.otf
> crates/bob-obsidian-assets/assets/print_fonts/Inter-SemiBoldItalic.otf
> crates/bob-obsidian-assets/assets/print_fonts/InterDisplay-SemiBold.otf
> crates/bob-obsidian-assets/assets/print_fonts/JetBrainsMono-Bold.ttf
> crates/bob-obsidian-assets/assets/print_fonts/JetBrainsMono-Regular.ttf
> crates/bob-obsidian-assets/assets/print_fonts/NotoEmoji-Regular.ttf
> crates/bob-obsidian-assets/assets/print_fonts/OFL.txt
> crates/bob-obsidian-assets/assets/print_fonts/README.md
> crates/bob-obsidian-assets/assets/print_fonts/SourceSerif4SmText-It.otf
> crates/bob-obsidian-assets/assets/print_fonts/SourceSerif4SmText-Regular.otf
> crates/bob-obsidian-assets/assets/print_fonts/SourceSerif4SmText-Semibold.otf
> crates/bob-obsidian-assets/assets/print_fonts/SourceSerif4SmText-SemiboldIt.otf
> crates/bob-obsidian-assets/scripts/web_clip/fonts/DEJAVU_LICENSE.txt
> crates/bob-obsidian-assets/scripts/web_clip/fonts/DejaVuSans.ttf
> crates/bob-obsidian-assets/scripts/web_clip/fonts/OFL.txt
> crates/bob-obsidian-assets/scripts/web_clip/fonts/README.md
> crates/bob-obsidian-assets/scripts/web_clip/vendor/DEFUDDLE_LICENSE
> crates/bob-obsidian-assets/scripts/web_clip/vendor/MERMAID_LICENSE
> crates/bob-obsidian-assets/scripts/web_clip/vendor/README.md
> crates/bob-obsidian-assets/scripts/web_clip/vendor/defuddle.full.js
> crates/bob-obsidian-assets/scripts/web_clip/vendor/mermaid.min.js
> crates/bob-obsidian-assets/src/lib.rs
> docs/README.md
> docs/_meta/budgets.yml
> docs/_meta/contracts.yml
> docs/_meta/environment_ignore.yml
> docs/_meta/lychee.yml
> docs/_meta/media.yml
> docs/_meta/mounts.yml
> docs/_meta/privacy.yml
> docs/_meta/privacy_baseline.txt
> docs/_meta/search_smoke.yml
> docs/_meta/url_contract.txt
> docs/_meta/url_mentions_ignore.txt
> docs/_templates/concept.md
> docs/_templates/how-to.md
> docs/_templates/hub.md
> docs/_templates/reference.md
> docs/_templates/tutorial.md
> docs/articles.md
> docs/assets/bob-mark.svg
> docs/assets/favicon.png
> docs/assets/favicon.svg
> docs/assets/fonts/BobMono-Regular.woff2
> docs/assets/fonts/Inter-Italic.woff2
> docs/assets/fonts/Inter-Regular.woff2
> docs/assets/fonts/InterDisplay-SemiBold.woff2
> docs/assets/fonts/OFL.txt
> docs/assets/media/cli/capture.svg
> docs/assets/media/cli/plan.svg
> docs/assets/social-card.png
> docs/attachments.md
> docs/bank.md
> docs/blocked-marks.md
> docs/capture.md
> docs/command-catalog.md
> docs/completion.md
> docs/concepts/freshness-and-the-review-walk.md
> docs/concepts/how-bob-fits-together.md
> docs/concepts/index.md
> docs/concepts/projects-and-dependencies.md
> docs/concepts/reference-library.md
> docs/concepts/tasks-and-lanes.md
> docs/concepts/today-and-the-pomodoro-ledger.md
> docs/concepts/why-the-vault-syncs-through-git.md
> docs/dashboard.md
> docs/dataview.md
> docs/date-marks.md
> docs/decay-ladder.md
> docs/develop/build.md
> docs/develop/ci.md
> docs/develop/contracts.md
> docs/develop/decisions.md
> docs/develop/index.md
> docs/develop/mac-capture/index.md
> docs/develop/migration-notes.md
> docs/develop/reader-testing.md
> docs/develop/release-checklist.md
> docs/develop/releases/how-the-release-train-works.md
> docs/develop/releases/index.md
> docs/develop/releases/keep-the-package-under-the-size-cap.md
> docs/develop/releases/pause-and-resume-releases.md
> docs/develop/releases/preview-the-next-release.md
> docs/develop/releases/publish-to-crates-io.md
> docs/develop/releases/recover-a-failed-release.md
> docs/develop/releases/reference.md
> docs/develop/releases/ship-a-hotfix.md
> docs/develop/releases/test-release-workflow-changes.md
> docs/develop/releases/update-the-rust-toolchain.md
> docs/develop/releases/withdraw-a-bad-release.md
> docs/develop/writing-docs.md
> docs/event-link-times.md
> docs/frees-marks.md
> docs/freshness.md
> docs/gcal-notes.md
> docs/gcal.md
> docs/getting-started.md
> docs/gkeep.md
> docs/gmail.md
> docs/guides/acknowledge-bank-transactions.md
> docs/guides/add-prerequisites.md
> docs/guides/capture-from-your-mac.md
> docs/guides/connect-google-calendar.md
> docs/guides/connect-google-mail.md
> docs/guides/deploy-obsidian-plugins.md
> docs/guides/drain-google-keep.md
> docs/guides/file-email-from-your-phone.md
> docs/guides/fix-mac-capture-bob-resolution.md
> docs/guides/index.md
> docs/guides/install-a-tagged-release.md
> docs/guides/install-everything.md
> docs/guides/keep-ready-under-cap.md
> docs/guides/link-emails-to-tasks.md
> docs/guides/link-related-tasks.md
> docs/guides/plan-events-you-dont-own.md
> docs/guides/point-bob-at-your-vault.md
> docs/guides/recover-bob-refs.md
> docs/guides/recover-mac-capture.md
> docs/guides/recover-reference-job.md
> docs/guides/resolve-mac-capture-hotkey-conflict.md
> docs/guides/resolve-vault-conflict-copy.md
> docs/guides/restore-mac-capture-permissions.md
> docs/guides/run-bob-from-obsidian.md
> docs/guides/run-morning-review.md
> docs/guides/save-link-to-reading-queue.md
> docs/guides/see-task-mentions.md
> docs/guides/send-email-from-obsidian.md
> docs/guides/sync-vault-across-machines.md
> docs/highlights-clip.md
> docs/highlights-create.md
> docs/highlights-ref-sync.md
> docs/index.md
> docs/keep-moving-marks.md
> docs/mail-link-marks.md
> docs/notebooks.md
> docs/obsidian-sync-exclusions.md
> docs/off-clock-link-chips.md
> docs/overrides/.gitkeep
> docs/overrides/compatibility.html
> docs/overrides/main.html
> docs/overrides/partials/actions.html
> docs/overrides/partials/bob-compatibility.html
> docs/overrides/partials/bob-contract.html
> docs/overrides/partials/bob-meta.html
> docs/overrides/partials/bob-provenance.html
> docs/overrides/partials/header.html
> docs/overrides/partials/search.html
> docs/overrides/partials/tags.html
> docs/periods.md
> docs/plan.md
> docs/plugins.md
> docs/pomodoro-homes.md
> docs/projects.md
> docs/randomize.md
> docs/records.md
> docs/ref-jobs.md
> docs/ref.md
> docs/reference/by-component.md
> docs/reference/capture-syntax.md
> docs/reference/cli/albums.md
> docs/reference/cli/articles.md
> docs/reference/cli/attachments.md
> docs/reference/cli/bank.md
> docs/reference/cli/capture-complete.md
> docs/reference/cli/capture-drawers.md
> docs/reference/cli/capture-parse.md
> docs/reference/cli/capture-pomodoro-name.md
> docs/reference/cli/capture-pomodoros.md
> docs/reference/cli/capture-related.md
> docs/reference/cli/capture-rewrite.md
> docs/reference/cli/capture-sections.md
> docs/reference/cli/capture-targets.md
> docs/reference/cli/capture-task-id.md
> docs/reference/cli/capture-tasks.md
> docs/reference/cli/capture-templates.md
> docs/reference/cli/capture.md
> docs/reference/cli/clipboard.md
> docs/reference/cli/completion.md
> docs/reference/cli/freshness.md
> docs/reference/cli/gcal.md
> docs/reference/cli/gkeep.md
> docs/reference/cli/gmail.md
> docs/reference/cli/index.md
> docs/reference/cli/nightly.md
> docs/reference/cli/notebooks.md
> docs/reference/cli/periods.md
> docs/reference/cli/plan.md
> docs/reference/cli/plugins.md
> docs/reference/cli/pomodoro.md
> docs/reference/cli/projects.md
> docs/reference/cli/query.md
> docs/reference/cli/ready.md
> docs/reference/cli/records.md
> docs/reference/cli/ref.md
> docs/reference/cli/relations.md
> docs/reference/cli/stats.md
> docs/reference/cli/task.md
> docs/reference/cli/types.md
> docs/reference/cli/vault-sync.md
> docs/reference/compatibility.md
> docs/reference/configuration.md
> docs/reference/glossary.md
> docs/reference/index.md
> docs/reference/json-outputs.md
> docs/reference/mac-capture/index.md
> docs/reference/releases.md
> docs/reference/vault-format.md
> docs/robots.txt
> docs/start/first-bob-day.md
> docs/start/index.md
> docs/start/install.md
> docs/start/is-bob-for-me.md
> docs/start/mac-capture.md
> docs/start/obsidian.md
> docs/stats.md
> docs/stylesheets/bob.css
> docs/task-archive.md
> docs/task-depen
>
> … and 72302 more characters

> **+1** by `dq--1` · 2026-11-12 16:25:56 EST
> **Observed since:** 2026-11-12 16:20:24 EST
>
> Album header validation independently reproduced the stale ignored index collision on bob-cli workspace 15. git ls-files returns no tracked index; git check-ignore identifies .gitignore:4. Moving ignored generated mount output aside before retrying. 🔒 album-docs-check.log
>
> **Attachments:**
> - 🔒 album-docs-check.log · text/plain · 884 bytes (private attachment)

> **+1** by `bob-cli-lk.land` · 2026-11-14 22:01:36 EST
> **Observed since:** 2026-11-14 21:52:32 EST
>
> Landing bob-cli-lk: bob-cli-lk.1 note #2 independently reported the bob-plugins reference/plugins index.md collision on its unchanged clean base during docs-check. Source audit at 92f5d1c8 confirms validate_mount_targets still treats an existing unmanifested source-hub index as committed without checking tracked/ignored status. Same root cause as this task; no fresh docs failure claimed here and no new duplicate task. Gmail source changes do not touch mounts.py.

> **+1** by `bob-cli-na.land` · 2026-11-18 16:57:11 EST
> **Observed since:** 2026-11-18 16:47:41 EST
>
> From bob-cli-na landing (proposal by bob-cli-na.3 note #1): just docs-check failed on clean base in an ephemeral bob-cli workspace with the 'bob-plugins reference/plugins mount collides with committed landing page' error; bob-cli-na.8 later passed docs-check (447 passed, 1 skipped) in a workspace with the linked bob-plugins checkout materialized. Same mount-collision root cause.

> **+1** by `bob-cli-no.land` · 2026-11-19 17:43:15 EST
> **Observed since:** 2026-11-19 17:29:15 EST
>
> Proposed by bob-cli-no.1 note #3. Landing independently confirms the source classification defect still exists at mounts.py:807-813; phase clean-base collision is attributed, not a claimed fresh reproduction. Same existing issue and impact.

> **+1** by `bob-cli-pf.1.1.land` · 2026-11-22 21:06:41 EST
> **Observed since:** 2026-11-22 20:57:26 EST
>
> bob-cli-pf.1.1 land agent, 2026-11-23: reproduced in workspace bob-cli on master 3e480e4a via bob-plugins 'BOB_CLI_DIR=<workspace> npm run docs:check' -> "mount 'bob-plugins' -> 'reference/plugins': refusing to overwrite authored file .../docs/reference/plugins/albums.md; mount copies own only previously copied outputs". Same root cause as this task: target/ (and so target/docs/mount-manifest.json) is gone while the gitignored, untracked copies under docs/reference/plugins/ remain (mtime 2026-11-22 07:53). This hits the per-file branch at tools/docs/bob_docs/mounts.py:869 (destination.exists() and not in owned), not only the source_hub index branch, so the fix must treat ignored+untracked unmanifested copies as stale mount output in both checks. Also proposed by bob-cli-pf.1.1.5 note #2.

> **+1** by `bob-cli-pl.4.1.land` · 2026-11-24 14:11:44 EST
> **Observed since:** 2026-11-24 14:06:01 EST
>
> Proposed by bob-cli-pl.4.1.1 note #2: BOB_CLI_DIR-scoped npm run docs:check hit the bob-plugins index.md/reference/plugins index collision with committed source unchanged. Same mount collision reported here; phase .3 #3 later passed docs:check (447 pass, 1 skip). No new task or unresolved epic blocker; attributed phase report rather than a fresh reproduction.

> **+1** by `g4--code` · 2026-11-26 13:38:38 EST
> **Observed since:** 2026-11-26 12:14:04 EST
>
> Independent reproduction in bob-cli_19 on 2026-11-26: just docs-check fails with the same bob-plugins/reference/plugins index.md collision. git ls-files confirms the destination is untracked, and git check-ignore resolves it to .gitignore:4, matching the stale ignored mount-output root cause in this bead. The capture implementation did not touch docs mounts.
>
> **References:** file:explicit:447de1fa045a4bc1a4da61c9

## References

- file:explicit:447de1fa045a4bc1a4da61c9

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-it: bob-docs calls a stale gitignored mount index.md a 'committed landing page' and fails docs-check [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1aq][1] | Related bead to bob-cli-jf; need context for impact report | 1 |
| read-by | [agent:bob-cli-iz.land][2] | Check whether the docs-check mount failure seen while landing bob-cli-iz is already tracked | 1 |
| read-by | [agent:bob-cli-j0.4][3] | Need verify the existing task that tracks the docs-check mounted-index collision | 1 |
| read-by | [agent:bob-cli-j5.6][4] | Check whether the docs-check mount collision duplicates this task bead | 1 |
| read-by | [agent:bob-cli-kr.4.1.2--1][5] | Check whether the unchanged bob-docs missing-page link failure is already tracked | 1 |
| read-by | [agent:bob-cli-kr.4.1.land][6] | Recheck follow-up tracker state for kr.4.1 landing triage | 1 |
| read-by | [agent:bob-cli-mx.land][7] | Check B follow-up duplicate (plugin index collision) | 1 |
| read-by | [agent:bob-cli-na.land][8] | Check whether na.3 docs-check mount collision follow-up duplicates this report | 1 |
| read-by | [agent:bob-cli-q8.3][9] | Check whether the existing docs mount collision task covers the clean-base documentation gate failure | 1 |
| read-by | [agent:bob-cli-r7.land][10] | Confirm close note carries verification evidence | 2 |
| read-by | [agent:dn--code][11] | Confirm whether the existing task already tracks this docs-check collision | 7 |
| read-by | [agent:g4--code][12] | Check whether this docs-check mount collision is the same failure observed in this implementation run. | 1 |
| read-by | [agent:gp--code][13] | Compare the docs-check missing idle-agenda URL with this existing docs gate task | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1aq/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-iz.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j0.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j5.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kr.4.1.2.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mx.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-na.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q8.3/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.dn.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.g4.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.md

<!-- sase:referenced-by:end -->
