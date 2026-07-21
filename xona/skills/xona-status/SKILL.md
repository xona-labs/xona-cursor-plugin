---
name: xona-status
description: >-
  Show the agent wallet's balances, addresses, spending caps, and recent
  spend. Use when the user asks for wallet status, balance, funding address,
  spending limits, or what the agent has spent.
---

# Xona wallet status

1. Call `xpay_balance` - report each network's balance and address (the user
   funds the Solana address with USDC).
2. Call `xpay_guardrail` - report the per-tx cap, per-day cap, and any
   allowed-host restrictions.
3. Call `xpay_report` with period `weekly` - summarize what was spent and on what.
4. Present it compactly: balances first, then caps, then notable spend. If
   every balance is zero, tell the user which address to fund and that paid
   tools won't work until then.
