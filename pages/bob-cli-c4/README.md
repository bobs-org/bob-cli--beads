# Bead: bob-cli-c4 — bob capture TEXT help claims unknown --flag before -- is rejected, but the guard only checks where TEXT begins

[Bead Pages](../README.md) / bob-cli-c4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.land.md) · **Size:** xsmall
**Created:** 2026-10-25 09:28:39 EDT · **Closed:** 2026-10-25 11:01:38 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8a][1] | Closed task whose fix (0afeb2f3) introduced capture_flag_guard and this help wording |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8a/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/capture/cli.rs:657 text_arg help; src/native/capture/mod.rs:149 find_unknown_long_flag`

The capture TEXT argument's help (src/native/capture/cli.rs:657-659, `text_arg`) says "unknown `--flag` before `--` is rejected". The guard that enforces this (`capture_flag_guard::find_unknown_long_flag`, called from src/native/capture/mod.rs:149, documented at mod.rs:180 as rejecting "an unknown alphabetic long option found where TEXT would begin") only inspects the position where TEXT begins. Once TEXT has started, later `--flag`-shaped tokens stay literal task text. For example, `bob capture buy milk --foo` captures "buy milk --foo" instead of rejecting it, although the help implies it would be rejected.

Fix: make the generated help (and any generated docs reference built from it) say exactly what the guard does, for example "an unknown `--flag` where TEXT would begin is rejected; later tokens stay literal". Alternatively, decide deliberately to widen the guard, but that is a behavior change that needs its own decision. Read the docs memory before editing user-visible CLI help and run `just docs-check`.

Provenance: first reported, unfixed, in the body of bob-cli commit 1194779f (agent chop.refresh_docs.bob-cli.2). The batch-9 lander (bob-cli-an.6.6.6.5.6.5.5.6.land) confirmed the help text and guard scope in source while reviewing post-start drift. The guard came from 0afeb2f3 (bob-cli-an.6.6.6.2, closed), the fix for closed bob-cli-8a.


`bob capture --help` misleads users and frontends such as Bob Mac Capture about which flags are refused, so a mistyped option after the text is silently captured as task text even though the help suggests it would be caught.

## Notes

[2026-10-25T15:01:38Z · bob-cli-an.6.6.6.5.6.5.5.6.6.land] Fixed by 633bc3f6 (batch-10 phase bob-cli-an.6.6.6.5.6.5.5.6.6.2): the TEXT help in all five capture-style commands now says 'an unknown --flag where TEXT would begin is rejected, later tokens stay literal', and the CLI reference pages were regenerated. The lander's integration commit ba523746 fixed the same overstatement in hand-authored docs/capture.md (saved_templates_unknown_flag, 'where the draft would begin'). The guard is unchanged (no widening decision). just docs-check passed (447 passed, 1 skipped); just check green.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-c4: bob capture TEXT help claims unknown --flag before -- is rejected, but the guard only checks where TEXT begins [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.2][1] | need task scope for capture help fix | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.land][2] | Confirm landing status | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.land.md

<!-- sase:referenced-by:end -->
