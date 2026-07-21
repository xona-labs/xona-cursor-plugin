# Changelog

## 0.1.3 - 2026-07-21

Flattened to a single-plugin repo per the Open Plugins standard
(open-plugins.com), the layout cursor.directory auto-detects.

- Plugin lives at the repo root: `.plugin/plugin.json` (canonical) with a
  Cursor-compat copy at `.cursor-plugin/plugin.json`
- MCP config at both `.mcp.json` (Open Plugins) and `mcp.json` (Cursor)
- Dropped the `.cursor-plugin/marketplace.json` / `xona/` subdirectory
  layout introduced in 0.1.2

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
