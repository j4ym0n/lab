# Claude Code in a private VPC

**One line:** Claude Code running on a small EC2 instance in my own VPC: no public ports, Bedrock reached over a PrivateLink VPC endpoint, access via Session Manager, auth via an instance IAM role (no API key).

**Why:**
- It's the enterprise pattern for "AI coding agent on private infrastructure", the setup clients will ask an FDE / GenAI consultant to stand up and defend to their security team.
- It's the natural next step after [bedrock-sandbox](../experiments/bedrock-sandbox/), which runs Claude Code on Bedrock from my Mac using a long-lived API key.
- It maps directly to governance work: managed settings, hooks, permissions and sandboxing on a box I control.
- **What it doesn't do:** it's not a personal productivity or privacy upgrade. For my own use it does what bedrock-sandbox already does, for ~$35–60/mo more. The only practical extra is an always-on remote box for long jobs.
- **Privacy, honestly:** the gain is marginal for one person. AWS makes the same no-training, no-sharing commitments whether calls come from my Mac or from inside the VPC, and traffic is already encrypted. PrivateLink matters for enterprise compliance and network control, not for me. It also puts my files on one more machine. The real privacy steps are Bedrock over the consumer plan (already done) and a self-hosted model (the separate GPU idea in IDEAS.md).
- **Do it for portfolio and consulting, not for privacy.**
- I chose it over OpenClaw (2026-12-11). OpenClaw's sandbox is off by default, it had prompt-injection CVEs in 2026 (e.g. CVE-2026-35650) and its third-party skills have shipped malware.

**Target architecture:**
```
Mac ──(Session Manager, no SSH)──▶ EC2 (Graviton, private subnet, no public IP)
                                     │  instance role: bedrock:InvokeModel* on approved models only
                                     ├──▶ VPC endpoint: bedrock-runtime  (PrivateLink)
                                     ├──▶ VPC endpoints: ssm, ssmmessages, ec2messages
                                     └──▶ egress: only what's required (see open questions)
Claude Code: CLAUDE_CODE_USE_BEDROCK=1, managed settings, sandbox on
CloudTrail on; Bedrock invocation logging deliberately decided (on = prompts stored in my account)
```

**Smallest useful version (two evenings):**
1. Evening 1: VPC with one private subnet, the four interface endpoints, a Graviton instance with an SSM-enabled role, and Session Manager access from the Mac (AWS CLI + Session Manager plugin, or the console's browser shell to avoid installing anything). Set up a budget alert first.
2. Evening 2: install Claude Code on the instance, point it at Bedrock with the instance role, prove a session works with outbound internet blocked except where needed, and add managed settings (permission rules plus one hook).
3. Write it up in `notes.md`: setup friction, what broke, what a client's security team would ask.

**Done when:** a Claude Code session on the instance completes a small task. The instance has no public IP and no inbound rules, uses no long-lived keys, and CloudTrail shows its Bedrock calls going over the endpoint.

**Cost / risk:**
- ~$35–60/mo if left running: small Graviton instance, ~$7/mo per interface endpoint per AZ (×4 endpoints, one AZ), plus tokens. Stop the instance when idle. Endpoints still bill while it's stopped, so tear them down (IaC makes that cheap) if the experiment pauses. These are estimates; check the AWS pricing calculator before building.
- Tokens: Sonnet for experiments, same as the sandbox.
- Risk is low: no personal accounts connected, and an IAM role scoped to specific model ARNs. The real risk is cost drift from forgotten endpoints. Use a budget alert plus a teardown script.

**Open questions:**
- Which endpoint does Claude Code on Bedrock call: `bedrock-runtime` or `bedrock-mantle`? That decides which VPC endpoint (and quota) is needed (carried over from sandbox notes).
- Does Claude Code need outbound internet beyond Bedrock (install, auto-update, telemetry)? Can those be turned off or routed through a proxy, or is a NAT gateway (~$32/mo+) unavoidable? This is the key "air-gap-ish" question clients will ask.
- Console clicks, CloudFormation or CDK? CDK/CloudFormation makes teardown reliable and the result reusable for clients. Clicking first teaches more.
- Do cross-region / global inference profiles work through a regional VPC endpoint?
- Invocation logging: on or off for this experiment, and what's the client-facing guidance?

**Status / log:**
- 2026-12-11: captured; chosen over OpenClaw after comparing hosting options (Lightsail blueprint, EC2 + PrivateLink, self-hosted GPU)
- 2026-12-11: shaped
