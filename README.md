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
- Scoped API briefs: https://b3iq.org/llms-api/sandboxes.txt (plus `browsers`, `render`, `routines`, `actions`, `deploy`, `harnesses`, `inference`)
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

- Remote Streamable HTTP: `https://api.b3iq.org/mcp`
- Local stdio server: `npx -y @b3iq/mcp@0.3`
- Claude Code quick command:

```bash
claude mcp add --transport http b3iq https://api.b3iq.org/mcp
```

Create a scoped `B3IQ_API_KEY` at https://b3iq.org/dashboard/keys.

## Integrity

- `skills/b3iq/SKILL.md` SHA-256: `ae2699c223a5c55260ae9539c2c72e6b471f158a2e1c28a20fc3cf03e181f62f`
- MCP Registry package: `org.b3iq/platform` (`0.3.3`)
