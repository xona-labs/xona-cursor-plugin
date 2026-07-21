---
name: xona-reposcan
description: >-
  Run a paid (~$0.05) security scan on this repo via zauth - secrets,
  injection risks, dependency issues. Use when the user asks to security-scan
  or audit the current repo with Xona/zauth.
---

# Security-scan this repo (paid, ~$0.05)

1. Get the repo's public URL: `git remote get-url origin`. If there is no
   public remote, stop and tell the user the scan needs a public repo URL.
2. Confirm with the user: "This scan costs about $0.05 USDC from the agent
   wallet - proceed?" Do not continue without a yes.
3. Call `xpay_zauth_reposcan { repoUrl }`.
4. If the result says the scan is still running, save its `sessionToken` (the
   long JWT, not the scanId) and poll `xpay_zauth_scan_status { sessionToken }`
   until it completes. NEVER call `xpay_zauth_reposcan` again for the same
   repo - that pays a second time.
5. Report findings grouped by severity, each with the affected file and a
   suggested fix. Offer to apply the fixes.
