# Bead: bob-cli-s1.5 — Summaries for the vault's prose notes

[Bead Pages](../README.md) / [bob-cli-s1](README.md) / bob-cli-s1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.ge` · **Assignee:** `bob-cli-s1.5` · **Size:** xsmall
**Created:** 2026-11-29 11:53:06 EST · **Closed:** 2026-11-29 12:53:49 EST
**Plan:** [202611/prose\_summaries.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/prose_summaries.md)

## Description

vault: write summaries for every prose note in the vault. Add `summary: ""` to the prose template, a Summary column to prose.base, and the rule to the vault's AGENTS.md. Verify with `bob prose list`.

## Notes

[2026-11-29T17:53:42Z · bob-cli-s1.5] PROPOSED FOLLOW-UP: prose.base lists the _templates/new_prose.md template as a prose note — its filter lacks the file.inFolder("_templates") == false guard that notebooks.base has, so the template row (now with an empty Summary) shows in the 📝 Prose notes view.

[2026-11-29T17:53:49Z · bob-cli-s1.5] Vault commit 579e1b8a1 (auto-committed and pushed by bob vault-sync; exactly 4 files): sase_blog_contents.md gains a one-line summary (110 chars, from the plan); _templates/new_prose.md gains summary: "" after type:; prose.base gains note.summary (displayName Summary) right after formula.title in order; AGENTS.md line 15 states the one-line summary: rule and the optional one-line > [!summary] section callout. Verified with the new bob build (HEAD 0b5ea0fd): bob prose list shows 1 prose note with its summary dek and no summary-missing finding (remaining 4 findings are pre-existing pseudo-footnote warnings); bob prose format -a -c exits 0 (1 unchanged). No bob-cli repo changes.

## Dependencies

- **Depends on:** [bob-cli-s1.1](bob-cli-s1.1.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [bob-cli-s1.6](bob-cli-s1.6.md) ✓ · ⧖ 2026-11-29

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s1.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s1.land/README.md

<!-- sase:referenced-by:end -->
