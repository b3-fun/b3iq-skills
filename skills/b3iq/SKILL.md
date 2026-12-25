---
name: b3iq
description: Use B3IQ Platform primitives (agents, deploy, sandboxes, browsers, render, tools, automations), serverless or owned-machine inference, and MCP tools via the b3iq CLI, @b3iq/mcp, @b3iq/sdk, Python b3iq, or HTTPS REST. Trigger when asked to run code in an isolated B3IQ sandbox, run a hosted coding agent, capture or automate web pages with B3IQ Browsers, render video or screenshots, call B3IQ Tools or Automations (the actions and routines APIs), deploy a GitHub repo or b3iq.yaml, call B3IQ Inference, or configure B3IQ MCP.
---

# B3IQ

B3IQ runs AI infrastructure from bare metal to agents: dedicated NVIDIA machines you can own in a US facility, single-tenant Workcells, and the B3IQ Platform API.

## Not to confuse

- **B3IQ Platform + Serverless Inference + Remote MCP**: `https://api.b3iq.org`
  - Auth: `Authorization: Bearer $B3IQ_API_KEY`.
  - Products: Sandboxes (`/v1/sandboxes`), Browsers (`/v1/vision/*`), Render (`/v1/render/*`), Automations (`/v1/routines`), Tools (`/v1/actions/*`), Deploy (`/v1/deploy/inspect`, `/v1/deploys`), Agents (`/v1/agents/*`), Vault (`/v1/vault/connections`), Serverless Inference (`/v1/infer`), Remote MCP (`/mcp`).
- **Owned-Machine Dedicated Inference**: `https://api.b3iq.org/v1`
  - Auth: a key made in the account or organization that owns the machines. Any other gets no models and `404 no_eligible_nodes`.
  - No per-request charge, and no fallback to ours. `https://b3iq.org/v1/api` is the same.
- **CLI package**: `b3iq` on npm (`npm i -g b3iq`, v0.3.5+). Platform commands (`sandbox`, `browsers`, `render`, `routines`, `actions`, `deploy`, `harness`, `vault`, `billing`, `keys`) and owned-machine commands (`machines`, `models`, `inference`, `ssh`). `inference --shared` (v0.3.10+) needs no machine.
- **MCP package**: `@b3iq/mcp` on npm (`npx -y @b3iq/mcp`, v0.3.3+) for local stdio, or Streamable HTTP directly at `https://api.b3iq.org/mcp`.
- **SDKs**: `@b3iq/sdk` on npm (TypeScript) and `b3iq` on PyPI (Python). For models, any account can use the OpenAI or Anthropic SDK with base URL `https://api.b3iq.org/v1/infer` and any model `GET /v1/infer/models` lists, such as `b3iq/qwen3.5-9b`.

## Verify access first

```bash
export B3IQ_API_KEY="b3iq_key_..."

# REST check (models any account can call)
curl -fsS -H "Authorization: Bearer $B3IQ_API_KEY" https://api.b3iq.org/v1/infer/models

# CLI check (machine-readable JSON)
b3iq sandbox list --json
```

If `B3IQ_API_KEY` is missing or the API returns `401`, ask a workspace admin or developer to create a scoped key for **Models and Platform** at `https://b3iq.org/dashboard/keys?tab=api`. Then repeat the check.

No account? The user signs up at `https://b3iq.org/dashboard/platform?auth=sign-up` and claims $2 at `https://b3iq.org/dashboard/platform/billing` (no card).

## Fastest path for agents: MCP

### Remote Streamable HTTP (no local install)

- Endpoint: `https://api.b3iq.org/mcp`
- Transport: POST only (`Content-Type: application/json`)
- Auth header: `Authorization: Bearer <B3IQ_API_KEY>`
- Protocol versions supported: `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`

Query parameters keep tool schemas small and focused:

- `?toolsets=sandboxes,vision,parse,render,routines,infer,platform,listeners,agents` adds toolsets to the 16 core tools
- Published routines run through the `routine_run` tool. Only the local server lists them as tools of their own (`--routines all`)
- `?tools=vision_scrape,sandbox_create,sandbox_exec` exposes only the named tools
- `?detail=compact` (default) or `?detail=full` controls JSON input schema verbosity

### Local stdio server

```json
{"mcpServers": {"b3iq": {"command": "npx", "args": ["-y", "@b3iq/mcp"], "env": {"B3IQ_API_KEY": "b3iq_key_..."}}}}
```

### Default 16 core MCP tools

- **Browsers**: `vision_scrape`, `vision_map`, `vision_crawl`, `vision_act`, `parse_document`
- **Render**: `render_screenshot`, `render_video`
- **Sandboxes**: `sandbox_create`, `sandbox_exec`, `sandbox_read_file`, `sandbox_write_file`, `sandbox_delete`
- **Automations**: `routine_run`
- **Tools**: `actions_search`, `actions_describe`, `actions_call`

Prefer `vision_scrape` over plain HTTP fetch for JavaScript-rendered pages, and `parse_document` for a PDF. Prefer `sandbox_create` + `sandbox_exec` for untrusted code, builds, or package installs. For long jobs (`vision_crawl`, `render_video`, `routine_run`), pass `wait_s` or poll with the returned `job_id`.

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
b3iq browsers sessions --json
b3iq parse ./report.pdf > report.md
```

### Render

```bash
b3iq render create https://b3iq.org/pricing --format png --json
b3iq render create https://b3iq.org/pricing --format mp4 --goal "Walk through Pricing v4 rates" --json
b3iq render list --json
b3iq render get <vid_...|shot_...> --json
```

### Automations (`b3iq routines`)

```bash
b3iq routines list --json
b3iq routines create --file routine.json --json
b3iq routines trigger <routine-id> --input '{"repo":"b3-fun/b3iq"}' --json
```

### Tools (`b3iq actions`)

```bash
b3iq actions list --json
b3iq actions list --query github --json
b3iq actions invoke <namespace>/<pack>/<action>@<version> --input '{"key":"val"}' --json
```

### Deploy, Manifest, App, and Scaffolding

```bash
# Scaffold and validate a starter project (canonical b3iq.yaml)
b3iq new app my-service
b3iq manifest validate ./my-service/b3iq.yaml --json
b3iq manifest schema --version 1

# Pre-flight inspect or deploy directly from GitHub (public repos need no token)
b3iq deploy inspect https://github.com/b3-fun/b3-deep-research --json
b3iq deploy b3-fun/b3-deep-research --branch main --dry-run
b3iq deploy b3-fun/b3-deep-research --yes

# Plan and apply a local b3iq.yaml (works in git repos and plain directories)
b3iq apply --dry-run
b3iq apply --yes
b3iq deploy list --json
b3iq deploy get <deploy-id> --json
b3iq deploy redeploy <deploy-id> --json
b3iq deploy rollback <deploy-id> --json

# Keep a sandbox serving (publishing a sandbox as an app answers 503 until it deploys):
# PUT /v1/sandboxes/{id}/lease, then POST /v1/sandboxes/{id}/ports/{port}/host for its own HTTPS host

# Manage running apps
b3iq app status my-service --json
b3iq app logs my-service --service web --follow
b3iq app link my-service --ttl 3600
b3iq app rollback my-service --yes
b3iq app down --app my-service --yes
```

### Agents

Agents (`b3iq harness`) are on for every organization; event triggers (which also need Listeners) and replays are enabled per organization.

```bash
b3iq harness kinds --json
b3iq harness ls --json
b3iq harness launch opencode --name coder --model b3iq/default --prompt "Check repo health" --wait 60
b3iq harness launch claude-code --name reviewer --provider anthropic --connection conn_... --instructions "Review PRs"
b3iq harness deploy -f harness.json --json
b3iq harness run coder "Add unit tests for the billing ledger" --key ci --follow
b3iq harness sessions coder --json
b3iq harness trace <session-id> --json
b3iq harness replay <session-id> --json
b3iq harness rm coder --key ci
```

### When a run goes wrong

```bash
b3iq traces list --status error  # failed turns and why (CLI 0.3.6+; MCP: traces_list, traces_get)
b3iq traces get <id>             # every call of one
```

### Vault (write-only secrets)

Never pass secret values as CLI arguments or inside prompts. Always pipe via stdin:

```bash
printf '%s' "$THIRD_PARTY_TOKEN" | b3iq vault set GITHUB_TOKEN --value-stdin --hosts api.github.com
b3iq vault list --json
b3iq vault get <conn_...> --json
b3iq vault delete <conn_...>
```

## Billing, budgets & 402 recovery (x402 and /pay)

If a request returns HTTP `402`, use the response code to choose how to recover.

- For `credits_exhausted`, a key with `billing:topup` can request a Coinbase `x402_url` through `POST https://control-plane.b3iq.org/v1/billing/topups` (or `b3iq billing topup --amount 25`), within the workspace daily and per-request caps.
- **Human-in-the-loop Express Payment Hand-Off (`/pay/<token>`):** When a run hits `402 credits_exhausted` or `402 spend_cap_exceeded`, call `POST https://control-plane.b3iq.org/v1/billing/handoffs` (`action: "topup"` or `"raise_key_cap"`), share `pay_url` (`https://b3iq.org/pay/<token>`) with a workspace admin or developer, and long-poll `GET /v1/billing/handoffs/{token}?wait_s=50` until `status: "completed"`. Over MCP (`https://api.b3iq.org/mcp`), use the hand-off from the 402 response when available. If it has no hand-off link, request one through the API above. Check its status with `b3iq_check_payment_handoff`.
- **SDK hook & interval key budgets:** `@b3iq/sdk` throws `B3IQPaymentRequiredError` with `err.recovery` and supports `onPaymentRequired` for automatic 402 retry. Scope agent keys with `daily`, `weekly`, `monthly`, or `lifetime` spend caps on the API keys tab, or with a provisioning key (`keys:manage`), which can make keys and change the ones it made.

```bash
b3iq billing status --json
b3iq billing handoff --amount 25 --reason "Finish browser crawl" --wait
# With a provisioning key (keys:manage) in B3IQ_API_KEY:
b3iq keys create --name worker --spend-cap 15 --interval daily --scopes sandboxes:run,browsers:run,inference:run
```

## In application code: the SDK

In an app, service or script, call B3IQ through `@b3iq/sdk` (TypeScript) or `b3iq` (Python), not a hand-written HTTP client. The SDK reads `B3IQ_API_KEY`, retries a busy API, sends idempotency keys, waits on jobs and raises `B3IQError` with the API's `code`, `status` and `detail`. A service deployed from `b3iq.yaml` needs no key: its `uses:` list grants what it may call (`b3iq new agent` scaffolds one).

```ts
import { B3IQ } from "@b3iq/sdk"; // npm install @b3iq/sdk

const b3iq = new B3IQ();
const page = await b3iq.vision.scrape({ url: "https://b3iq.org/pricing", formats: ["markdown"] });
const sandbox = await b3iq.sandboxes.createSandbox({ template: "base" });
try {
  const run = await b3iq.sandboxes.exec(sandbox.id, { cmd: "python3 -c 'print(2 + 2)'" });
  console.log(run.stdout);
} finally {
  await b3iq.sandboxes.deleteSandbox(sandbox.id);
}
```

Python has the same methods in snake_case, with the body as a `dict` and results as dicts:

```python
from b3iq import B3IQ  # pip install b3iq

b3iq = B3IQ()
page = b3iq.vision.scrape({"url": "https://b3iq.org/pricing", "formats": ["markdown"]})
sandbox = b3iq.sandboxes.create_sandbox({"template": "base"})
```

Every method: `https://docs.b3iq.org/sdks/typescript.md` and `https://docs.b3iq.org/sdks/python.md`.

## Direct HTTPS REST (`https://api.b3iq.org`)

Every route is in the OpenAPI spec below. Models are OpenAI-compatible:

```bash
curl -fsS https://api.b3iq.org/v1/infer/chat/completions \
  -H "Authorization: Bearer $B3IQ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"b3iq/qwen3.5-9b","messages":[{"role":"user","content":"Reply with OK."}]}'
```

## Pricing v4 (direct USD rates)

No seat fees or credit multipliers. Failed pages and renders are free; failed automation steps and tool calls that ran count. Every model's price: https://docs.b3iq.org/billing/pricing

| Product | Unit | List price | Notes |
| --- | --- | --- | --- |
| Sandboxes (compute) | vCPU-hour used | $0.07 | Metered per second on actual CPU time used |
| Sandboxes (memory) | GiB-hour held | $0.03 | Interactive sandbox RAM, billed while it runs; a paused sandbox bills nothing |
| Deploy (kept services) | GiB-hour held | $0.015 | $0.07/vCPU-hr + $0.03/GiB-hr ($0.015 for Deploy-app services) |
| Browsers (page capture) | 1,000 pages | $1.00 | $0.75/1k (>100k/mo), $0.50/1k (>1M/mo); failed captures $0 |
| Browsers (live sessions) | Browser-hour | $0.10 | $0.08/hr (>7,500 hrs/mo) |
| Browsers (documents) | 1,000 pages | $1.00 | $0.75/1k (>100k/mo), $0.50/1k (>1M/mo); failed parses $0 |
| Render (video) | Rendered video minute | $0.30 | $0.15/min (>500), $0.05/min (>2,000); failed renders $0 |
| Render (screenshots) | 1,000 screenshots | $1.00 | $0.75/1k (>100k/mo), $0.50/1k (>1M/mo); failed captures $0 |
| Render (inspections) | Inspection second | $0.002 | Failed inspections $0 |
| Text to speech | 1M characters | $4.00 | |
| Automations (steps) | 1M steps | $10.00 | Steps that call a URL or wait; per item in a map |
| Tools | 1,000 pack calls | $0.30 | Hosted tool calls $0.05 per 1,000 · no per-call fee for B3IQ's own hosted tools · building blocks (scrape, screenshot, exec) bill at their own product's rate |
| Inference | 1M input tokens (Qwen3.5 9B) | $0.17 | $0.03 per 1M cached input · $0.25 per 1M output · on our machines at /v1/infer, and on the shared pool by request in the beta · no per-token charge on machines you own |
| Network transfer | Egress GiB | $0.00 | Included under daily account caps (5 / 20 / 50 GiB/day) |
| Dedicated Workcell | Per engagement | By quote | Managed service: B3IQ runs the full Platform and your models on machines only your organization uses; get a quote at https://b3iq.org/book-a-call?from=skill&for=workcell&intent=quote |

## Rules for safe autonomous use

1. **Credentials stay in Vault**: Reference `conn_...` IDs or browser profiles in tool calls; never inline passwords, cookies, or third-party tokens into prompts or CLI flags.
2. **Idempotent retries**: Pass `Idempotency-Key` (or `--idempotency-key`) on mutating `POST` requests so retries never duplicate sandboxes, renders, or deploys.
3. **Human gates stay human**: Never attempt to solve or bypass CAPTCHAs, bot challenges, or 2FA screens; stop and hand off to the user.
4. **Honest feature availability**: Desktops, Custom Domains, and agent triggers and replays are enabled per organization by flag. If an endpoint returns `403` or `404` with a feature-flag error, or `422 agent_trigger_invalid` with reason `flag`, inform the user rather than retrying in a loop.
5. **Clean up sandboxes**: Delete short-lived sandboxes (`sandbox_delete` or `b3iq sandbox delete`) as soon as verification completes to stop held-RAM metering.

## Further reading (progressive disclosure)

- Cold-start summary (<5 KB): `https://b3iq.org/llms-quickstart.txt`
- Scoped per-product API briefs (<10 KB each): `https://b3iq.org/llms-api/{agents,deploy,sandboxes,inference,browsers,render,tools,automations}.txt`
- Full site index: `https://b3iq.org/llms.txt`
- Platform overview: `https://b3iq.org/platform.md`
- Pricing v4 schedule: `https://b3iq.org/pricing.md`
- Workcells overview: `https://b3iq.org/workcells.md`
- Inference overview: `https://b3iq.org/inference.md`
- API Catalog (RFC 9727): `https://b3iq.org/.well-known/api-catalog`
- MCP Server Card: `https://b3iq.org/.well-known/mcp/server-card.json`
- Platform OpenAPI: `https://api.b3iq.org/openapi.json`
- Owned-machine OpenAPI: `https://b3iq.org/openapi.json`
- Documentation (append `.md` to any page): `https://docs.b3iq.org`
