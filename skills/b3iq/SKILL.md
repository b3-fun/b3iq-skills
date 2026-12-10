---
name: b3iq
description: Use B3IQ Platform primitives (sandboxes, browsers, render, routines, actions, deploy, harnesses), serverless or owned-machine inference, and MCP tools via the b3iq CLI, @b3iq/mcp, @b3iq/sdk, Python b3iq, or HTTPS REST. Trigger when asked to run code in an isolated B3IQ sandbox, capture or automate web pages with B3IQ Browsers, render video or screenshots, invoke B3IQ Actions or Routines, deploy from a sandbox, call B3IQ Inference, or configure B3IQ MCP.
---

# B3IQ

B3IQ runs AI infrastructure from bare metal to agents: dedicated NVIDIA machines you can own in a US facility, single-tenant Workcells, and the B3IQ Platform API for sandboxes, browsers, render, routines, actions, deploy, harnesses, and inference.

## Not to confuse

- **B3IQ Platform + Serverless Inference + Remote MCP**: `https://api.b3iq.org`
  - Auth: `Authorization: Bearer $B3IQ_API_KEY` (or saved `b3iq login` session in the CLI).
  - Products: Sandboxes (`/v1/sandboxes`), Browsers (`/v1/vision/*`), Render (`/v1/render/*`), Routines (`/v1/routines`), Actions (`/v1/actions/*`), Deploy (`/v1/apps/{app}/deploys`, `/v1/deploys`), Harnesses (`/v1/agents/*`), Vault (`/v1/vault/connections`), Serverless Inference (`/v1/models`, `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, `/v1/embeddings`, `/v1/rerank`), Remote MCP (`/mcp`).
- **Owned-Machine Dedicated Inference Facade**: `https://b3iq.org/v1/api`
  - Auth: API key scoped to machines owned by your account or organization (`b3iq.org/dashboard/keys`).
  - No per-request charge on your own machine; no shared pool fallback.
- **CLI package**: `b3iq` on npm (`npm i -g b3iq`, v0.3.3+). Supports both Platform commands (`sandbox`, `browsers`, `render`, `routines`, `actions`, `deploy`, `harness`, `vault`) and owned-machine commands (`machines`, `models`, `chat`, `keys`).
- **MCP package**: `@b3iq/mcp` on npm (`npx -y @b3iq/mcp`, v0.3.3+) for local stdio, or Streamable HTTP directly at `https://api.b3iq.org/mcp`.
- **SDKs**: `@b3iq/sdk` on npm (TypeScript) and `b3iq` on PyPI (Python). OpenAI and Anthropic SDKs also work directly against `https://api.b3iq.org/v1`.

## Verify access first

Before mutating resources, verify your key works:

```bash
export B3IQ_API_KEY="b3iq_key_..."

# REST check (serverless inference model list)
curl -fsS -H "Authorization: Bearer $B3IQ_API_KEY" https://api.b3iq.org/v1/models

# CLI check (machine-readable JSON)
b3iq sandbox list --json
```

If `B3IQ_API_KEY` is missing or returns `401`, direct the user to create a scoped key at `https://b3iq.org/dashboard/keys` or run `b3iq login`.

## Fastest path for agents: MCP

### Remote Streamable HTTP (no local install)

- Endpoint: `https://api.b3iq.org/mcp`
- Transport: POST-only Streamable HTTP (`Content-Type: application/json`)
- Auth header: `Authorization: Bearer <B3IQ_API_KEY>`
- Protocol versions supported: `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`

Query parameters keep tool schemas small and focused:

- `?toolsets=sandboxes,vision,render,routines,infer,platform,listeners,agents` adds opt-in toolsets alongside the 15 core tools
- `?packs=github,slack` mounts third-party action packs as direct tools
- `?routines=all` or `?routines=nightly-audit` mounts published routines as direct tools
- `?tools=vision_scrape,sandbox_create,sandbox_exec` exposes only the named tools
- `?detail=compact` (default) or `?detail=full` controls JSON input schema verbosity

### Local stdio server

```json
{
  "mcpServers": {
    "b3iq": {
      "command": "npx",
      "args": ["-y", "@b3iq/mcp"],
      "env": {
        "B3IQ_API_KEY": "b3iq_key_..."
      }
    }
  }
}
```

### Default 15 core MCP tools

- **Browsers**: `vision_scrape`, `vision_map`, `vision_crawl`, `vision_act`
- **Render**: `render_screenshot`, `render_video`
- **Sandboxes**: `sandbox_create`, `sandbox_exec`, `sandbox_read_file`, `sandbox_write_file`, `sandbox_delete`
- **Routines**: `routine_run`
- **Actions**: `actions_search`, `actions_describe`, `actions_call`

Prefer `vision_scrape` over basic HTTP fetch when reading JavaScript-rendered pages. Prefer `sandbox_create` + `sandbox_exec` for untrusted code, builds, or package installs, and always call `sandbox_delete` when finished. For long jobs (`vision_crawl`, `render_video`, `routine_run`), pass `wait_s` or poll with the returned `job_id`.

## CLI quick recipes (`b3iq`)

Every Platform command accepts `--json`, `--quiet` (IDs only), `--project <id>`, and `--idempotency-key <key>`.

### Sandboxes

```bash
b3iq sandbox list --json
b3iq sandbox create --template base --vcpu 2 --memory 2048 --name build-check --json
b3iq sandbox get <sandbox-id> --json
b3iq sandbox exec <sandbox-id> -- python3 -m pytest -q
b3iq sandbox pause <sandbox-id>
b3iq sandbox resume <sandbox-id>
b3iq sandbox delete <sandbox-id>
```

### Browsers

```bash
b3iq browsers read https://docs.b3iq.org --format markdown
b3iq browsers read https://example.com --format markdown --stealth
b3iq browsers sessions --json
```

### Render

```bash
b3iq render create https://b3iq.org/pricing --format png --json
b3iq render create https://b3iq.org/pricing --format mp4 --goal "Walk through Pricing v4 rates" --json
b3iq render list --json
b3iq render list --screenshots --json
b3iq render get <vid_...|shot_...> --json
```

### Routines

```bash
b3iq routines list --json
b3iq routines create --file routine.json --json
b3iq routines trigger <routine-id> --input '{"repo":"b3-fun/b3iq"}' --json
b3iq routines delete <routine-id>
```

### Actions

```bash
b3iq actions list --json
b3iq actions list --query github --json
b3iq actions invoke <namespace>/<pack>/<action>@<version> --input '{"key":"val"}' --json
```

### Deploy

```bash
b3iq deploy list --json
b3iq deploy --from-sandbox <sbx_...> --app staging-api --port 3000 --json
b3iq deploy get <deploy-id> --json
```

### Harnesses (organization rollout)

Harnesses are enabled per organization. Check available kinds first:

```bash
b3iq harness list --json
b3iq harness run <agent-name> "Add unit tests for the billing ledger" --key default --json
```

### Vault (write-only secrets)

Never pass secret values as CLI arguments or inside prompts. Always pipe via stdin:

```bash
printf '%s' "$THIRD_PARTY_TOKEN" | b3iq vault set GITHUB_TOKEN --value-stdin --hosts api.github.com
b3iq vault list --json
b3iq vault get <conn_...> --json
b3iq vault delete <conn_...>
```

## Direct HTTPS REST (`https://api.b3iq.org`)

```bash
# 1. Inference (OpenAI-compatible chat completions)
curl -fsS https://api.b3iq.org/v1/chat/completions \
  -H "Authorization: Bearer $B3IQ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3-32b","messages":[{"role":"user","content":"Summarize RFC 9727 in two sentences."}]}'

# 2. Scrape a rendered page to Markdown
curl -fsS https://api.b3iq.org/v1/vision/scrape \
  -H "Authorization: Bearer $B3IQ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://b3iq.org/pricing","formats":["markdown"]}'

# 3. Create an isolated sandbox
curl -fsS https://api.b3iq.org/v1/sandboxes \
  -H "Authorization: Bearer $B3IQ_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: sbx-init-001" \
  -d '{"template":"base","vcpu":2,"memory_mib":2048}'
```

## Pricing v4 (direct USD rates)

No seat fees, no credit multipliers, no failed-job charges:

| Product | Unit | List price | Notes |
| --- | --- | --- | --- |
| Sandboxes (compute) | vCPU-hour used | $0.07 | Metered per second on actual CPU time used |
| Sandboxes (memory) | GiB-hour held | $0.03 | Interactive sandbox RAM |
| Deploy (kept services) | GiB-hour held | $0.015 | Half interactive RAM rate + $0.07/vCPU-hr used |
| Browsers (page capture) | 1,000 pages | $1.00 | $0.75/1k (>100k/mo), $0.50/1k (>1M/mo); failed captures $0 |
| Browsers (live sessions) | Browser-hour | $0.10 | $0.08/hr (>7,500 hrs/mo) |
| Render (video) | Rendered video minute | $0.30 | $0.15/min (>500), $0.05/min (>2,000); failed renders $0 |
| Actions | 1,000 calls | $0.30 | Plus any optional third-party publisher fee |
| Inference | 1M tokens | Per model | Input, cached input, and output rates at `/inference` |
| Network transfer | Egress GiB | $0.00 | Included under daily account caps (5 / 20 / 50 GiB/day) |
| Dedicated Workcell | Machine / month | $500 | Platform fee for single-tenant Platform cluster on dedicated hardware |

## Rules for safe autonomous use

1. **Credentials stay in Vault**: Reference `conn_...` IDs or browser profiles in tool calls; never inline passwords, cookies, or third-party tokens into prompts or CLI flags.
2. **Idempotent retries**: Pass `Idempotency-Key` (or `--idempotency-key`) on mutating `POST` requests so retries never duplicate sandboxes, renders, or deploys.
3. **Human gates stay human**: Never attempt to solve or bypass CAPTCHAs, bot challenges, or 2FA screens; stop and hand off to the user.
4. **Honest feature availability**: Harnesses, Swarms, Desktops, and Custom Domains roll out by organization flag. If an endpoint returns `403` or `404` with a feature-flag error, inform the user rather than retrying in a loop.
5. **Clean up sandboxes**: Delete short-lived sandboxes (`sandbox_delete` or `b3iq sandbox delete`) as soon as verification completes to stop held-RAM metering.

## Further reading (progressive disclosure)

- Cold-start summary (<5 KB): `https://b3iq.org/llms-quickstart.txt`
- Scoped per-product API briefs (<10 KB each): `https://b3iq.org/llms-api/{sandboxes,browsers,render,routines,actions,deploy,harnesses,inference}.txt`
- Full site index for agents: `https://b3iq.org/llms.txt`
- Platform overview (Markdown): `https://b3iq.org/platform.md`
- Pricing v4 schedule (Markdown): `https://b3iq.org/pricing.md`
- Workcells overview (Markdown): `https://b3iq.org/workcells.md`
- Inference overview (Markdown): `https://b3iq.org/inference.md`
- API Catalog (RFC 9727): `https://b3iq.org/.well-known/api-catalog`
- MCP Server Card: `https://b3iq.org/.well-known/mcp/server-card.json`
- Platform OpenAPI spec: `https://api.b3iq.org/openapi.json`
- Owned-machine OpenAPI spec: `https://b3iq.org/openapi.json`
- Documentation (append `.md` to any page): `https://docs.b3iq.org`
