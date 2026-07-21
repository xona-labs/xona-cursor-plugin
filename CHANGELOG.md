# Changelog

## 0.1.1 - 2026-07-21

Restructured to the open plugin spec (open-plugins.com/plugin-builders).

- Manifest now at `.plugin/plugin.json` (a copy remains at
  `.cursor-plugin/plugin.json` for Cursor compatibility)
- MCP config renamed from `mcp.json` to `.mcp.json`
- `/xona-status` and `/xona-reposcan` commands converted to skills
  (`skills/xona-status/`, `skills/xona-reposcan/`)

## 0.1.0 - 2026-07-16

Initial release.

- Bundled xpay MCP server (`npx -y @xona-labs/xpay mcp`) - full wallet + payment toolset, zero-config wallet on first run
- `xona` skill: discover → pay → result flow, AgenC escrow hires, safety model
- `xona-integrate` skill: add payments to your own agents with the TypeScript SDK
- `/xona-status` and `/xona-reposcan` commands
- Always-on spend-safety rule
