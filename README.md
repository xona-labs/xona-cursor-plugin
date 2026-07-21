# Xona Agent Wallet & Payments for Cursor

Give Cursor's agent its own wallet. Discover 20k+ paid APIs and agent services,
pay per call with x402 / USDC, run paid security scans on the repo you're
working in, and scaffold payments into the agents you build - all without
leaving the editor.

Built on [`@xona-labs/xpay`](https://www.npmjs.com/package/@xona-labs/xpay)
([GitHub](https://github.com/xona-labs/xpay) · [site](https://xpay.xona-agent.com)).

## What you get

| Component | What it does |
|---|---|
| **MCP server** (`.mcp.json`) | The full xpay toolset: `xpay_discover`, `xpay_use`, `xpay_do`, `xpay_balance`, `xpay_transfer`, `xpay_swap`, `xpay_trade`, zauth repo scans, X (Twitter) data, AgenC marketplace hires. |
| **`xona` skill** | Teaches the agent the discover → pay → result flow, payment routing, AgenC escrow hires, and the safety model. |
| **`xona-integrate` skill** | Teaches the agent to add payments to *your* agent projects with the TypeScript SDK (`createXPay`, `forClaude`/`forOpenAI`/`forGemini`). |
| **`xona-status` skill** | Wallet balances, addresses, spending caps, recent spend. |
| **`xona-reposcan` skill** | Paid (~$0.05) security scan of the current repo: secrets, injection risks, dependency issues. |
| **Spend-safety rule** | Always on: paid tools require explicit user approval, free lookups preferred, guardrail blocks are surfaced, never bypassed. |

## Zero-config wallet

On first run the MCP server generates a wallet for the agent and persists it
under `~/.xpay`. Fund its Solana address with USDC (ask the agent for its
wallet status and it tells you the address) and paid tools work. No API keys,
no signup.

Already have a wallet? Set `XPAY_SOLANA_SECRET` in the server's `env`.

## Safety model

Spending is capped *below* the model: per-transaction and per-day USD limits
plus an optional allowed-host list are enforced before any signature - a
misbehaving or prompt-injected model cannot exceed them. The bundled rule
additionally requires the agent to confirm every paid call with you first.

## Try it

- *"What's trending on Robinhood Chain?"* - free market data
- *"Find me a paid image-generation API and show prices"* - catalog discovery
- *"Show me the agent wallet status"* - wallet + caps at a glance
- *"Run a Xona security scan on this repo"* - the killer demo: a real x402
  micropayment that buys a security scan of the repo you're sitting in

## License

MIT © Xona Labs
