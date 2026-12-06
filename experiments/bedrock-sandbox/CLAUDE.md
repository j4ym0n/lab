# Bedrock sandbox

Learning project: running Claude through my own Amazon Bedrock account (not my Claude subscription).
Goal: hands-on knowledge of how enterprises run Claude on AWS, for FDE / GenAI consulting work.

- Claude Code here runs on Bedrock via `.claude/settings.json`. The API key lives only in `.claude/settings.local.json` (gitignored).
- Every call costs real money on my AWS bill. Prefer Sonnet for experiments; ask before long or looped runs.
- Keep notes on what differs from Anthropic's own API (missing features, setup friction, IAM gotchas) in `notes.md`. That's the consulting material.
