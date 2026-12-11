# Ideas backlog

Status: `new` · `shaping` · `building` · `parked` · `done`

| Idea | Why it matters | Status | Link |
|---|---|---|---|
| Claude on my own Amazon Bedrock | Learn how enterprises run Claude on AWS (FDE / consulting) | building | [experiments/bedrock-sandbox](experiments/bedrock-sandbox/) |
| Read-only digest agent on Bedrock | First agent: full setup, IAM, and cost picture with no risk | new | |
| Agent hosted in AWS (e.g. scheduled Lambda) | The always-on pattern clients will ask about | new | |
| Claude Code on EC2 in a private VPC (Bedrock via PrivateLink, Session Manager, no public ports) | The enterprise pattern for running Claude Code on private infra; next step after bedrock-sandbox. Chosen over OpenClaw (sandbox off by default, 2026 injection CVEs) | shaping | [ideas/claude-code-private-vpc](ideas/claude-code-private-vpc.md) |
| Self-hosted open-weight model on a rented GPU (vLLM on L40S/H100, on demand) | The "we run our own models" skill; ~$1–3/hr only while on, vs ~$1.2k for a Mac mini. Needs a non-Claude agent (e.g. OpenClaw, sandboxed) | new | |
| Bedrock vs Anthropic API field notes | Turn sandbox notes into a consulting-ready comparison | new | |
| Local inbox brief (`/inbox` skill over Mail.app via AppleScript, optional launchd schedule) | Duet-style email summaries for self-hosted mail; no installs, stays on the Mac | new | |
