# Bead: bob-cli-13m.1.7 — Record the clip modifier decision

[Bead Pages](../README.md) / [bob-cli-13m.1](bob-cli-13m.1.md) / bob-cli-13m.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.md) · **Assignee:** `bob-cli-13m.1.7` · **Size:** small
**Created:** 2026-12-22 14:48:45 EST · **Closed:** 2026-12-23 08:48:21 EST
**Plan:** [202612/capture\_clip\_modifiers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md)

## Description

record: apply the approved decision edits after both repositories land and regenerate the docs.

## Notes

[2026-12-23T13:48:21Z · bob-cli-13m.1.7] Both repositories had landed first: bob-cli 57785aaea, 07495a37e, fe577bdf0, 8d323e836 and bob-mac-capture 7ea8cb49, 8e0b92f7 are on master. Added decisions:capture-clip-modifiers-say-file-and-now (claim, rejected alternatives, costs, evidence commits, reopening conditions) and marked decisions:capture-clip-is-line-owned superseded in part: only live sites share one read; its accepted text is unchanged. No other memory record was edited. Ran sase memory init and just docs-gen; the roster and docs/develop/decisions.md show both records with working links. Verified on the final tree: every just check gate, run as parallel parts (fmt and clippy clean; lib 11,068, cli 5,696 and 989 other tests passed, 0 failed, 6 ignored; doctests ok), and just docs-check passes all gates. No epic symbols. No bob-mac-capture changes.

## Dependencies

- **Depends on:** [bob-cli-13m.1.6](bob-cli-13m.1.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13m.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.7/README.md) | [bob-cli-13m.1.7](bob-cli-13m.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`82b9cd1`](https://github.com/bobs-org/bob-cli/commit/82b9cd186c787b7e3eabde3a8023e7eb08f4d407) | docs(capture): record why clip modifiers say file and now | [bob-cli-13m.1.7](bob-cli-13m.1.7.md) | 2026-12-23 08:49:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13m.1.7][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.7/README.md

<!-- sase:referenced-by:end -->
