# x402station Agent Skills

Agent skill for using [x402station.io](https://x402station.io) as an independent pre-payment safety layer before paying x402 endpoints.

x402station measures endpoint risk signals such as zombie services, decoys, dead endpoints, price traps, concentration risk, and never-paid catalog ghosts. It does not replace your wallet, facilitator, marketplace, or policy engine.

## Install

In Claude Code:

```bash
/plugin marketplace add sF1nX/x402station-agent-skills
/plugin install x402station@x402station-agent-skills
```

The installed skill teaches agents to call x402station preflight before signing `PAYMENT-SIGNATURE`.

## Contents

- `.claude-plugin/marketplace.json` — Claude Code marketplace manifest.
- `skills/x402station/SKILL.md` — canonical x402station agent skill mirrored from `https://x402station.io/skill.md`.

## Canonical Sources

- Skill URL: https://x402station.io/skill.md
- Agent skills index: https://x402station.io/.well-known/agent-skills
- MCP server: https://github.com/sF1nX/x402station-mcp
- OpenAPI: https://x402station.io/api/openapi.json
- x402 signals spec: https://x402station.io/spec

## License

MIT.
