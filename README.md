# Undefineds Plugin Marketplace

Shared plugin marketplace for Undefineds tools.

This repository is the marketplace index. Plugin sources may live in other
Undefineds repositories; the current `solid-modeling` plugin is sourced from
`undefinedsco/models`.

## Install

Antigravity (`~/.gemini/config/plugins/`):

Antigravity loads plugins whose root directory contains a `plugin.json` manifest
(`linx-symphony` ships one directly; `xpod-cli` can be installed from
`undefinedsco/xpod` at `v0.4.49` once its root manifest is present or copied
alongside its `skills/` directory):

```bash
mkdir -p ~/.gemini/config/plugins
git clone --depth 1 --branch main https://github.com/undefinedsco/marketplace.git /tmp/undefineds-marketplace
cp -R /tmp/undefineds-marketplace/plugins/linx-symphony ~/.gemini/config/plugins/linx-symphony

git clone --depth 1 --branch v0.4.49 https://github.com/undefinedsco/xpod.git /tmp/undefineds-xpod
cp -R /tmp/undefineds-xpod/plugins/xpod-cli ~/.gemini/config/plugins/xpod-cli
rm -rf /tmp/undefineds-marketplace /tmp/undefineds-xpod
```

Codex:

```bash
codex plugin marketplace add undefinedsco/marketplace --ref main
codex plugin add solid-modeling@undefineds
codex plugin add xpod-cli@undefineds
codex plugin add linx-capture@undefineds
codex plugin add linx-symphony@undefineds
```

Claude Code:

```bash
claude plugin marketplace add undefinedsco/marketplace
claude plugin install solid-modeling@undefineds
claude plugin install xpod-cli@undefineds
claude plugin install linx-capture@undefineds
claude plugin install linx-symphony@undefineds
```

## Plugins

- `solid-modeling` - shared Solid/RDF modeling guidance from
  `github.com/undefinedsco/models/plugins/solid-modeling`.
- `xpod-cli` - spec-aligned Xpod CLI guidance from
  `github.com/undefinedsco/xpod/plugins/xpod-cli`.

- `linx-capture` - portable Capture skill from this marketplace repository.
- `linx-symphony` - portable Symphony skill from this marketplace repository.
