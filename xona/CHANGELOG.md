# Changelog

## 0.1.2 - 2026-07-21

Restructured to Cursor's official marketplace layout (github.com/cursor/plugins).

- Repo is now a plugin marketplace: root `.cursor-plugin/marketplace.json`
  with the plugin in the `xona/` subdirectory
- MCP config restored to `mcp.json` (Cursor's expected name; an `.mcp.json`
  copy is kept for open-plugins/Claude Code compatibility)
- Canonical manifest at `.cursor-plugin/plugin.json` (an open-plugins-spec
  copy is kept at `.plugin/plugin.json`)

## 0.1.1 - 2026-07-21

Restructured to the open plugin spec (open-plugins.com/plugin-builders).

- `/xona-status` and `/xona-reposcan` commands converted to skills
  (`skills/xona-status/`, `skills/xona-reposcan/`)

## 0.1.0 - 2026-07-16

Initial release.

- Bundled xpay MCP server (`npx -y @xona-labs/xpay mcp`) - full wallet + payment toolset, zero-config wallet on first run
- `xona` skill: discover → pay → result flow, AgenC escrow hires, safety model
- `xona-integrate` skill: add payments to your own agents with the TypeScript SDK
- `/xona-status` and `/xona-reposcan` commands
- Always-on spend-safety rule
