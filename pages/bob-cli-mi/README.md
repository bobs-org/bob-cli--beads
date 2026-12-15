# Bead: bob-cli-mi — bob capture --dry-run prints 'would savefile/…': clip confirmation verb column is exactly as wide as 'would save'

[Bead Pages](../README.md) / bob-cli-mi

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.63.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.63.cld/README.md) · **Size:** small
**Created:** 2026-11-16 16:29:19 EST · **Closed:** 2026-11-17 11:07:11 EST

## Description

\## Bug

- **Location:** `src/native/capture/output.rs:7340 print_clip_file_confirmation`

\```bash
T=$(mktemp -d); printf -- '---\ntype: "[[area]]"\nparent: "[[area]]"\n---\n# Mac Inbox\n\n## Tasks\n' > $T/mac_inbox.md
BOB_CLIPBOARD_CMD="echo $HOME/tmp/screencasts/20261116_155943.mp4" bob capture -b $T --dry-run 'x %c'
\# → "[dry-run] ok would savefile/20261116_155943.mp4"   (no space between verb and path)
\```

**Root cause:** `print_clip_file_confirmation` formats `{verb:<10}` (`src/native/capture/output.rs:7340`), and `"would save"` is exactly 10 characters, so nothing pads it. Widening the field to 11 (or adding a literal space) fixes it. Update any golden test that pins the old column.


Cosmetic: every dry-run %c attachment or snippet confirmation runs the verb into the path, which hurts the human output's readability.

## Notes

[2026-11-17T16:07:11Z · 1dh] Obsolete: ff563ebd (2026-11-16) widened the clip confirmation verb column to {verb:<11} (src/native/capture/output.rs:7364) with test clip_file_confirmations_pad_verbs_and_append_sizes. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `research.63.final` · 2026-11-16 16:48:06 EST
> **Observed since:** 2026-11-16 16:33:34 EST
>
> Independent root-cause confirmation by the research.63 lead consolidator on current master: src/native/capture/output.rs:7333 defines the verb 'would save' (exactly 10 chars) and :7340 formats it as {verb:<10}, so the pad width adds no separator before the saved path. Widening to 11 or adding a literal space fixes it, as the bead says.
>
> **References:** file:explicit:fae4509c7e0c8863e10f3616

## References

- file:explicit:fae4509c7e0c8863e10f3616

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-mi: bob capture --dry-run prints 'would savefile/…': clip confirmation verb column is exactly as wide as 'would save' [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.63.final][1] | Check for duplicate before corroborating padding bug | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.63.final/README.md

<!-- sase:referenced-by:end -->
