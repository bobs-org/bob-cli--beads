# Bead: bob-cli-mh — %c and bob attachments import copy files vault-sync will refuse (≥95 MiB) or git ignores (.heic, .zip, …)

[Bead Pages](../README.md) / bob-cli-mh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.63.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.63.cld/README.md) · **Size:** medium
**Created:** 2026-11-16 16:29:06 EST · **Closed:** 2026-11-17 11:07:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1k][1] | Same vault-sync 95 MiB / GitHub 100 MiB limit; 1k was oversize old_lib PDFs, this is the capture-time path that can create new ones |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1k/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/capture_clip/files.rs:126 plan_attachments`

**Repro (scratch vault, dry run, nothing written):**

\```bash
T=$(mktemp -d); printf -- '---\ntype: "[[area]]"\nparent: "[[area]]"\n---\n# Mac Inbox\n\n## Tasks\n' > $T/mac_inbox.md
S=$(mktemp -d); truncate -s 100M $S/big.mov
BOB_CLIPBOARD_CMD="echo $S/big.mov" bob capture -b $T --dry-run 'Big clip %c'
\# → plans "- [[file/big.mov]]" and "would save file/big.mov" with no refusal
cd ~/bob && git check-ignore -q img/x.heic && echo IGNORED   # also avif, tif/tiff, bmp, ico, file/x.zip, file/x.docx
\```

**Two gaps, one remediation site.** `plan_attachments` (`src/native/capture_clip/files.rs:126`) runs `fs::read(source)` without checking size or sync-ability, and `bob attachments import` (and the Z path-bullet import) reuses it:

1. **Size.** A copied file of 95 MiB or more (`vault_sync::LARGE_FILE_LIMIT_BYTES`) makes `preflight_one_file` (`src/native/vault_sync.rs:1274`) return `CycleError::fatal`. Every later `bob vault-sync` on that host fails until someone deletes the file by hand.
2. **Ignored extensions.** `IMAGE_EXTENSIONS` copies `.heic/.avif/.tif/.tiff/.bmp/.ico` into `img/`, and the vault allowlist `.gitignore` ignores all of them. Any `file/` extension outside the allowlist (`.zip`, `.docx`, …) is ignored too. The capture succeeds, but the embed or link is broken on every other host, silently.

**Suggested fix:** check `fs::metadata(source).len()` before reading. Refuse at or above `LARGE_FILE_LIMIT_BYTES`, with a new `too_large` code for `bob attachments import`, and add a structured `attachment_large` capture warning at or above `LARGE_FILE_WARNING_BYTES` (50 MiB). When `BOB_DIR` is a git work tree, run the planned destinations through one `git check-ignore --stdin` and refuse ignored ones with an actionable message. Update `docs/capture.md` (Clipboard) and `docs/attachments.md`.

Found while researching video embeds for `%c`; that design would route `.mp4` clips through the same planner, which makes trigger 1 much more likely. Report: `research:202611/video_clip_embeds_and_z_viewer__cld.md`.


Trigger 1 stops all vault git sync on the capturing host (athena/apollo/Mac) until someone notices and removes the file by hand. Trigger 2 produces vault notes whose embeds and links work only on one host, with no warning. Both are reachable today from one `%c` capture in Bob Mac Capture.

## Notes

[2026-11-17T16:07:17Z · 1dh] Obsolete: 74834270 (bob-cli-mj.3, 2026-11-16) adds the copy size limit (capture_clip/files.rs:41), the attachment_large warning, check_gitignored_destinations, and the too_large / not_synced codes for bob attachments import. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `research.63.final` · 2026-11-16 16:48:01 EST
> **Observed since:** 2026-11-16 16:33:34 EST
>
> Independent verification by the research.63 lead consolidator: read vault_sync.rs:32-33,1274-1281 confirming LARGE_FILE_WARNING_BYTES=50 MiB and fatal LARGE_FILE_LIMIT_BYTES=95 MiB preflight, and ran git check-ignore -v against the live vault: img/test.heic -> ignored by '*' (never syncs), vid/test.ogv ignored, while file/test.mp4 and vid/test.mp4 are tracked via the extension allowlist — confirming both triggers and that the allowlist is extension-based, not directory-based. The consolidated video-capture report recommends exactly this bead's remediation (plan-time size refuse + git check-ignore --stdin guard) as adjustments A2/A3 and flags it as worth shipping even if the video feature slips.
>
> **References:** file:explicit:fae4509c7e0c8863e10f3616

## References

- file:explicit:6d693be34cc1dede32d715e1
- file:explicit:fae4509c7e0c8863e10f3616

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-mh: %c and bob attachments import copy files vault-sync will refuse (≥95 MiB) or git ignores (.heic, .zip, …) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mr.land--2][1] | Need related bead status for T1 closeout | 1 |
| read-by | [agent:research.63.final][2] | Check for duplicate before corroborating attachment guard bug | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.63.final/README.md

<!-- sase:referenced-by:end -->
