# Bead: bob-cli-8h — Record the decision that saved capture templates are bob-owned and checked out, not popped

[Bead Pages](../README.md) / bob-cli-8h

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-8b.land` · **Size:** small
**Created:** 2026-10-16 11:55:23 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8i][1] | Decision-record half of the same bob-cli-8b memory follow-up; link the glossary term to it |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8i/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-8b.2 note #1, bob-cli-8b.3 note #1, and bob-cli-8b.5 note #1 (epic bob-cli-8b, plan plan:202610/saved_capture_templates.md). The epic's auto decision `memory_saved_templates_decision = no` skipped this record, so no memory was changed in the epic. This bead is the decision-record half; the glossary strand is a separate task. Small: one fully specified strand from the accepted plan, not new design work.

---

\## Memory update

- **Path:** `decisions/saved-templates-are-checked-out.md`

Add an accepted decisions strand `decisions:saved-templates-are-checked-out` (use `/sase_memory_write`). Claim: saved capture templates are a bob-owned shelf of `@@template:` blocks (never rows) at `$XDG_STATE_HOME/bob-cli/capture/templates.json`, saved by `bob capture` only after a successful real template capture; a Bob Mac Capture Control-T pick is a checkout (origin held in app memory) that a successful capture settles by replace-by-origin (`--template-origin`) in one locked write, and abandoning leaves the original untouched. Alternatives rejected: a Mac-owned store (violates `decisions:mac-capture-is-a-thin-client`), a literal pop (the only copy vanishes on Discard/Control-C/quit/crash), and saving as a staged participant in the vault commit (see the research report's "Resolving the disagreements"). Cost: an edited checkout stashed with Control-C lands beside the original rather than replacing it. Reopens when cross-machine reuse, template names, or pinning are needed. Cite epic bob-cli-8b, plan:202610/saved_capture_templates.md, and research:202610/capture_template_shelf/capture_template_shelf.md.

## Notes

[2026-11-01T00:29:59Z · bob-cli-ey.1.1.5] bob-cli-ey.1.1.5 (cli-directives): the old template header form is gone. The `%t` directive on the draft's first item replaced it (`template_directive_misplaced` replaced `template_header_misplaced`; the `template_header` span is now a `directive` span with directive=template). Shelf content IDs are unchanged (canonical text already excluded the header), and `bob capture-templates show` / the `draft` field now render the definition with " %t" appended to its first line, then a blank line. Reword any text here that still says "@template:" to "%t".

[2026-11-17T16:10:50Z · 1dh] 2026-11-17 triage (re-scope): templates are now spelled %t, not the older template-route spelling; write the record against %t.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8h: Record the decision that saved capture templates are bob-owned and checked out, not popped [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-ey.1.1.5][2] | Check whether this open bead still names @@template: before noting that %t replaced it | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ey.1.1.5/README.md

<!-- sase:referenced-by:end -->
