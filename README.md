# Neurasix plugin for Claude

This repository publishes the Neurasix plugin for Claude. The plugin gives Claude access to the Neurasix
regulatory and accounting knowledge base (banking, IFRS and accounting standards, tax, insurance, capital
markets, commercial and labour law across multiple jurisdictions) and skills that answer with numbered
source citations.

- Plugin: [`plugins/neurasix`](plugins/neurasix) (see its README for usage and data handling)
- Marketplace manifest: [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)

## Install

In Claude Code: `/plugin marketplace add Neurasix-mirror-org/neurasix-claude-plugin`, then
`/plugin install neurasix@neurasix`.

On claude.ai: Plugins, Add, Add marketplace, then enter `Neurasix-mirror-org/neurasix-claude-plugin`.

Access to the Neurasix connector needs a Neurasix access code. Contact info@neurasix.com.

Privacy policy: https://neurasix.ai/privacy-policy/
