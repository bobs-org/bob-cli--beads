# Bead: bob-cli-cs — just docs-check published-URLs gate fails on two links to the nonexistent /bob-command-mode/ page

[Bead Pages](../README.md) / bob-cli-cs

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md) · **Size:** small
**Created:** 2026-10-26 15:31:11 EDT · **Closed:** 2026-10-27 02:57:23 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ce][1] | ce's command-mode docs (60eb7812, 6b1b6ec) added both broken links |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ce/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just docs-check` published-URLs gate (`bob-docs urls`)

`just docs-check` in bob-cli fails its published-URLs stage with two broken URL
obligations:

- `docs/guides/run-bob-from-obsidian.md:111` (bob-cli, from 60eb7812/97edc438)
- `docs/develop/plugin-apis.md:267` in bob-plugins (from 6b1b6ec, mounted at
  `develop/plugins/plugin-apis.md`)

Both link `https://bobs-org.github.io/bob-command-mode/`, which is not a built page.
The Bob Command Mode plugin reference is mounted from bob-plugins
`docs/bob-command-mode.md` at `/reference/plugins/bob-command-mode/` (see
`docs/_meta/mounts.yml`), so both links should point there (or use a relative link in
the plugin repo's own docs).

Deterministic: the gate reported `no built page for /bob-command-mode` on the batch-14
lander's run (2026-10-26, after lint and generated drift were cleared), and the
bob-cli-cc lander independently reported the same plugin-apis.md obligation. Owning
epic bob-cli-ce closed at 2026-10-26T19:18Z with the links still in place. Edit both
repos, run `just docs-check` in bob-cli with `BOB_DOCS_BOB_PLUGINS_DIR` pointing at the
bob-plugins checkout, and run `npm run docs:check` in bob-plugins.

Found by the batch-14 lander (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land).

---

\## CI failure

- **Node:** `just docs-check: published URLs (bob-docs urls)`

The URL resolver reports 'no built page for /bob-command-mode' deterministically; the built page lives at /reference/plugins/bob-command-mode/, and the cc lander reported the same obligation independently.

## Notes

[2026-10-27T06:57:23Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land] Fixed by batch-15 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.5: bob-cli b65bff1b and bob-plugins 1621bd6 point both Bob Command Mode links at https://bobs-org.github.io/reference/plugins/bob-command-mode/. Lander verification: no bobs-org.github.io/bob-command-mode link remains in either docs tree. just docs-check on bob-cli 2f004d77, with BOB_DOCS_BOB_PLUGINS_DIR at bob-plugins master 0b02193, passed every implemented gate: lint, generated drift, strict Zensical, published URLs (173 pages), offline lychee with fragments, edit links, search smoke, tutorial, CLI media determinism, and docs unit tests (447 passed, 1 skipped).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cs: just docs-check published-URLs gate fails on two links to the nonexistent /bob-command-mode/ page [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][1] | Confirm target task closed | 1 |
| read-by | [agent:bob-cli-ct.land][2] | Check whether the docs-check URL follow-up from ct.1/ct.2 is resolved | 1 |
| read-by | [agent:gp--code][3] | Determine whether this earlier gate failure is related but not a duplicate of the newly filed follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ct.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.md

<!-- sase:referenced-by:end -->
