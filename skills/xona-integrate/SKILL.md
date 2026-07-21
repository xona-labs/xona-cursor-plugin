---
name: xona-integrate
description: >-
  Add payments to an agent the user is building. Use when the user wants their
  own agent, bot, or app to discover paid APIs, pay per call (x402 / USDC),
  hold a wallet, or enforce spending caps - i.e. when writing code that uses
  the @xona-labs/xpay TypeScript SDK, not when this Cursor agent itself pays.
---

# Integrate Xona into the user's agent

`@xona-labs/xpay` is a TypeScript SDK that gives any agent a wallet plus
discover → pay → result in a few lines. Use this skill when the user is
*building* an agent that should spend, not when you (the Cursor agent) need to
pay - for that, use the Xona MCP tools directly.

## Install

```bash
npm install @xona-labs/xpay
```

Node 18+, ESM. No API key - the wallet *is* the credential.

## Core pattern

```ts
import { createXPay, rawSolanaSigner } from "@xona-labs/xpay";

const xpay = createXPay({
  networks: ["solana", "base"],
  signers: { solana: rawSolanaSigner({ secretKey: process.env.XPAY_SOLANA_SECRET! }) },
  guardrail: { maxPerTx: 0.5, maxPerDay: 5 }, // USD caps, enforced before signing
});

const results = await xpay.discover({ query: "weather api", limit: 5 });
const paid = await xpay.use({ resource: results[0], body: { city: "Tokyo" } });
console.log(paid.data); // the service's response - payment already settled
```

Or profile-backed (persistent wallet under `~/.xpay`, created via `xpay init`):

```ts
import { createXPay, loadProfile } from "@xona-labs/xpay";
const xpay = createXPay({ profile: await loadProfile({ passphrase: process.env.XPAY_PASSPHRASE }) });
```

## Wire it into an LLM agent loop

The SDK exports tool bundles per vendor - schema + handlers in one call:

```ts
import { forClaude } from "@xona-labs/xpay";   // also: forOpenAI, forGemini

const { tools, handlers } = forClaude(xpay);
// pass `tools` to the LLM; on a tool call, run: await handlers[name](input)
```

This gives the LLM the full xpay tool surface (discover, use, do, transfer,
balance, report, swap, ...) with spending caps enforced *below* the model - a
prompt-injected model still can't exceed the guardrail.

## Key surface

| API | Purpose |
|---|---|
| `createXPay(opts)` | Build the client: `profile` OR `networks` + `signers`, plus `guardrail` |
| `xpay.discover({ query, limit, sources })` | Search the paid-service catalog (free) |
| `xpay.use({ resource, body })` | Pay + call one service (x402 402-challenge handled) |
| `xpay.do({ query, body })` | Discover best match + pay + call, one step |
| `xpay.transfer({ amount, to, token })` | Direct USDC/SPL transfer, guardrail-gated |
| `xpay.balance()` / `xpay.report()` | Balances per network / spending report |
| `loadProfile` / `initProfile` | Persistent encrypted wallet under `~/.xpay` |
| `rawSolanaSigner` / `rawEvmSigner` | Bring-your-own-key signers |
| `forClaude` / `forOpenAI` / `forGemini` | Tool-calling bundles for agent loops |

## Guidance when writing this code

- **Never hardcode keys.** Read `XPAY_SOLANA_SECRET` / `XPAY_PASSPHRASE` from
  env; add them to `.env.example`, never to committed files.
- **Always set a guardrail** in generated code - `{ maxPerTx, maxPerDay }` at
  minimum. Suggest small defaults (e.g. $0.50 / $5) and let the user raise them.
- **Discovery is free; `use`/`do`/`transfer` spend real USDC.** Make the
  spending path explicit in generated code (log price before paying).
- Amounts in `accepts[].amount` are atomic USDC units - divide by 1_000_000
  for dollars.
- The same capabilities exist as a CLI (`npx @xona-labs/xpay discover|pay|balance`)
  and an MCP server (`npx -y @xona-labs/xpay mcp`) - offer those when the
  user's stack isn't TypeScript.
