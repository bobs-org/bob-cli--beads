# Bead: bob-cli-ig — Upgrade athena chezmoi from v2.13.1, then move cron: data to home/.chezmoidata/cron.yaml

[Bead Pages](../README.md) / bob-cli-ig

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ib.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ib.land.md) · **Size:** medium
**Created:** 2026-11-07 16:42:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-if][1] | both edit the cron: data in home/.chezmoidata.yaml; land the retire deletion before or with the data move |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-if/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Upgrade athena's chezmoi from v2.13.1 (`~/.nix-profile/bin/chezmoi`, built by nixpkgs). It
is the oldest chezmoi in the fleet: apollo runs v2.70.2 and the Mac v2.52.1. Then simplify
the crontab layer that v2.13.1 constrained:

- Move the `cron:` data from `home/.chezmoidata.yaml` into `home/.chezmoidata/cron.yaml`.
  v2.13.1 supports only the single root data file.
- Optionally refactor the `.chezmoitemplates/cron-*` partials to use `includeTemplate`.
  v2.13.1 lacks it, which forced every partial to render a whole output.

Keep `tests/bash/cron_render_test.sh`, `cron_sync_test.sh`, `cronctl_offline_test.sh`, and
`cronctl_test.sh` green, along with the byte-identical render check across the remaining
fleet versions. Update the docs that name the data path: the `/crontab` skill and its
generated copies, the crontab memory note, the chezmoi README `## Crontabs`, the cron
block's BEGIN marker text, and bob-cli `docs/vault-git-sync.md`. Changing the marker text is
safe: markers match on the `# BEGIN chezmoi-cron` prefix.


The bob-cli-ib epic had to support athena's v2.13.1 as installed. Upgrading a nix-managed
binary on athena and restructuring the data are separate changes, and the epic plan listed
them as an explicit follow-up.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ig: Upgrade athena chezmoi from v2.13.1, then move cron: data to home/.chezmoidata/cron.yaml [ready]"]
```
