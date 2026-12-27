# B3IQ Agent Skills

Official Agent Skill and MCP server manifest for [B3IQ](https://b3iq.org): isolated sandboxes, headless browsers, render, durable routines, action catalog packs, inference, and dedicated GPU machines.

## Install the B3IQ Skill

### With `skills.sh` (`npx skills`)

```bash
npx skills add b3-fun/b3iq-skills
```

### Direct URLs (for any coding agent)

- Agent quickstart (under 5 KB): https://b3iq.org/llms-quickstart.txt
- Canonical skill file: https://b3iq.org/skill.md
- Agent skills index (SHA-256 verified): https://b3iq.org/.well-known/agent-skills/index.json
- Scoped API briefs: https://b3iq.org/llms-api/sandboxes.txt (plus `agents`, `deploy`, `inference`, `browsers`, `render`, `tools`, `automations`)
- Documentation: https://docs.b3iq.org

### With the B3IQ CLI

```bash
npm install -g b3iq
# Verify your environment and run Platform commands directly:
b3iq sandbox create --template base --name check --json
# Agent setup helpers (available in b3iq >= 0.3.4):
# b3iq skill install --client claude
# b3iq mcp install --client all
```

## Connect B3IQ MCP

[![B3IQ Platform MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/org.b3iq/platform/badges/score.svg)](https://glama.ai/mcp/connectors/org.b3iq/platform)

You can browse B3IQ Platform's live MCP tools, check its quality score, or test the server online with [Glama MCP Inspector](https://glama.ai/mcp/connectors/org.b3iq/platform).

- Remote Streamable HTTP: `https://api.b3iq.org/mcp`
- Local stdio server: `npx -y @b3iq/mcp@0.3`
- Claude Code quick command:

```bash
claude mcp add --transport http b3iq https://api.b3iq.org/mcp
```

Create a scoped `B3IQ_API_KEY` at https://b3iq.org/dashboard/keys.

## Integrity

- `skills/b3iq/SKILL.md` SHA-256: `467813a438d033c93c1432101710c8b04d004b74719dadc8dd25888406ae4313`
- MCP Registry package: `org.b3iq/platform` (`0.3.14`)
