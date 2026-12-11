# Bedrock field notes

What differs from Anthropic's own platform, and setup friction worth warning clients about.

## Account setup (2026-12-06)
- **Dormant/new accounts start with every Claude quota at 0** (AWS default is millions of tokens/min). Symptom: Workbench says "not allowed for this account", even with payment method and model access in place. Fix: Service Quotas → Amazon Bedrock → request increase on the *cross-region* (geo) and/or *global* tokens-per-minute quota for the model. Requesting the default value may auto-approve; otherwise it becomes a support case. Budget days for this on a client engagement.
- Quotas are per model and per routing type (in-region / geo cross-region / global, plus separate `[bedrock-mantle endpoint]` quotas). Easy to raise the wrong one.
- Billing payment-preferences page failed to load at first; adding the card via Payment methods worked.
- New Bedrock console has no "Model access" page; access is per model in the Model catalog.
- Budgets only alert, they don't cap spend.
- **IAM users can't see costs by default**, even with AdministratorAccess. Cost Explorer shows "IAM user access not activated" until the root user turns on Account → *IAM user and role access to Billing information*. Unrelated to Bedrock quotas, but a common first-day confusion for clients.

## Platform differences vs Anthropic API
- **Price:** ~10% premium on cross-region rates in the console (Sonnet 5.5 $2.20/$11 vs $2/$10; Opus 5.5 $4.40/$22 vs $4/$20 per MTok). Console labels these illustrative; verify on the pricing page.
- **Max output:** 64K tokens on Bedrock vs 128K on Anthropic API.
- **Claude Managed Agents** appears in the Bedrock console (Agent solutions). Explore.
- Invocation logging is off by default; turning it on stores prompts/responses in your account (cost + data-governance question for clients).

## Open questions
- Does Claude Code on Bedrock use the bedrock-runtime or bedrock-mantle endpoint (which quota does it consume)?
- Requests-per-minute quota for newer models: exists or tokens-only?
