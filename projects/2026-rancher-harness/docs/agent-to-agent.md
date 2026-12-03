# Agent-to-agent interface

How another agent (e.g. Liz / rancher-ai-agent, a CI bot, another harness) can call Rancher Harness.

## What existed at the start

The dashboard already ran on a REST API:

| Method | Path | What |
|---|---|---|
| `GET` | `/api/runs` | list runs (newest first) |
| `POST` | `/api/runs` | start a run `{ issue, notes?, title?, runner?, maxIterations?, target?, inputs? }` (since then: `inputs` only, plus `enabled` and `from`, see below) |
| `GET` | `/api/runs/:id` | run state |
| `GET` | `/api/runs/:id/events` | Server-Sent Events stream of the run |
| `POST` | `/api/runs/:id/cancel` | cancel a run |
| `POST` | `/api/runs/:id/rerun` | restart from a step `{ step, prompt? }` |
| `DELETE` | `/api/runs/:id` | delete a run |
| `GET` | `/api/runs/:id/files/*path` | a file of the run (prompts, artifacts, logs, `SUMMARY.md`) |
| `GET` | `/api/config`, `/api/settings`, `/api/mcp`, `/api/status`, `/healthz` | pipeline, settings, MCP servers, restart status, health |

## Common patterns

1. **REST API + OpenAPI** – the caller agent uses plain HTTP; an OpenAPI spec describes the endpoints so agent
   frameworks can turn them into tools. Runs take minutes, so the usual shape is asynchronous: `POST /runs` →
   `202 Accepted` with the run id and a `Location`, then polling `GET /runs/:id`, a stream of events, or a webhook
   callback when the run finishes. **Simplest, and mostly in place.**
2. **MCP server** – the harness exposes tools (`start_run`, `get_run`, `cancel_run`, …) over MCP (streamable HTTP).
   Any MCP client – Copilot, Claude, rancher-ai-agent (Liz), which already uses MCP servers – can call them without
   custom code. Usually a thin layer over the REST API.
3. **A2A (Agent2Agent protocol)** – the dedicated agent-to-agent standard: an "agent card" at
   `/.well-known/agent.json` describes the skills; requests are JSON-RPC "tasks" with states
   (submitted / working / completed / failed), streamed over SSE or pushed by notifications. A good fit for
   long-running work, but more protocol than needed now.
4. **LangGraph Platform API** – the harness has a `langgraph.json`, so the LangGraph server exposes standard
   assistants / threads / runs endpoints. Tied to that runtime, and it bypasses the dashboard's run management.

## Choice

**REST first (pattern 1)**, then optionally a thin MCP layer on top of it (pattern 2) for LLM agents.

What the REST API needs to be a contract for other agents:

| Gap today | Addition |
|---|---|
| The API is shaped for the dashboard, no stable contract | Version it as `/api/v1/…` and publish an **OpenAPI spec** |
| No authentication for non-browser callers (locally localhost-only; in the cluster, Rancher's login protects it) | In the cluster an agent calls through Rancher's service proxy with a Rancher API token (`Authorization: Bearer <token>`), nothing new needed; optionally an API key for direct access |
| The result is spread over step artifacts | `GET /api/v1/runs/:id/result`: status, summary, each step's status and latest artifact (e.g. the pull request), in one object |
| No completion callback | Optional `callbackUrl` in `POST /runs`, called with the result when the run ends |
| Retries could start duplicate runs | Optional `Idempotency-Key` header on `POST /runs` |
| Inputs | Declared by the config (`inputs`: `issue`, `designLinks`, `jira`, …, each optionally `required`); the served OpenAPI spec and the MCP `startRun` tool carry their schema |

## What was built

In [rancher-harness](https://github.com/torchiaf/rancher-harness):

| Piece | Where |
|---|---|
| REST API `/api/v1/…` (the dashboard's `/api/…` is the same router) | `src/server/DashboardServer.ts`, `src/server/controllers/RunsController.ts` |
| **Static OpenAPI spec** – also served at `/api/v1/openapi.yaml` and `/api/v1/openapi.json` | `openapi.yaml` |
| `POST /runs` → `202 Accepted` + `Location`; `Idempotency-Key` → a repeat returns the same run (200) | `RunsController`, `RunManager.findByIdempotencyKey` |
| **Run inputs** – only the config's `inputs` (no hard-coded issue): `inputs: { <key>: <value> }`, a missing `required` one → 400; their JSON schema is generated into the served spec, so the MCP `startRun` tool lists them | `RunInputParser`, `McpEndpoint.withRunInputs` |
| **Steps on/off per run** – `enabled: { "<step id>": false }`; the defaults (each agent's `<AGENT>_ENABLED` setting, else `args.enabled`, else on) are in `getPipeline` `enabled`; a step turned off also turns off the steps that `require` it; a run cannot be rerun from a disabled step (409) | `StepSwitches`, `Orchestrator.rerunBlocker` |
| **Run again as a new run** – `from: <run id>` copies that run's inputs, prompt, title, runner, iterations and agents (built-in steps included); the other fields override them (`rerunRun` instead restarts the *same* run from one step) | `RunsController` |
| **Built-in steps** – steps of the harness itself (e.g. `memory`), run by every pipeline: listed in `getPipeline` `builtins`, their agents in `agents` (`builtin: true`), and turned on or off with `enabled` like any step | `Builtins`, `StepSwitches` |
| `GET /config` (`getPipeline`) returns a **summary** – steps, each agent's name / title / description, run inputs, defaults (~4 KB); `?view=full` adds every agent's SKILL.md, settings and tools (the dashboard uses it) | `ConfigController.summary` |
| `GET /runs` (`listRuns`) returns **summaries** – status, issue, running steps, summary or error – with `status` and `limit` filters; `?view=full` returns the whole states | `RunResult.summary` |
| `GET /runs/{id}/result`: status, steps, every step's latest artifact in `outputs` | `src/pipeline/RunResult.ts` |
| `GET /runs/{id}/wait?since=<cursor>`: returns as soon as a step finished or the run ended (≤ 240 s), with only the steps that finished since the previous call | `RunsController`, `RunResult.progress` |
| `callbackUrl`: the result is POSTed when the run ends (3 attempts), also after a rerun | `RunManager` (`request.json` in the run folder) |
| **MCP endpoint `POST /mcp`** (streamable HTTP, stateless): the operations of `openapi.yaml` marked `x-mcp-tool` are the tools, and a tool call is the same REST request | `src/server/McpEndpoint.ts` |

MCP tools: `getPipeline`, `listRuns`, `startRun`, `waitForRun`, `getRunResult`, `cancelRun`, `rerunRun`,
`sendMessage`, `waitForReply`, `listMessages` (the run's chat), `answerQuestion` (interrupt mode), `getRunFile`.

### Long runs

A run takes minutes, longer than a tool call or a chat turn should wait. So nothing blocks:

- `startRun` returns at once with the run id and the dashboard link;
- the caller agent follows it with `waitForRun`, passing back the `cursor` of the previous call: each call returns as
  soon as a step finishes (at most 4 minutes, under the MCP client's 5-minute read timeout) with only what is new, so
  the agent reports each step once and keeps following until the run ends; `getRunResult` gives the outcome;
- the caller's own limits still apply: rancher-ai-agent ends a turn after 25 LangGraph steps (about 10 tool calls)
  unless `LANGGRAPH_DEFAULT_RECURSION_LIMIT` is raised on its deployment – so Liz's prompt hands over after 7
  `waitForRun` calls, and "continue" resumes from the last `cursor`;
- `callbackUrl` is for services with an HTTP endpoint (CI, bots). It does not help a chat agent: the assistant has no
  endpoint to receive it and its turn is over by then.

### The caller: rancher-ai-agent (Liz)

rancher-ai-agent (`main`) loads its child agents from `AIAgentConfig` resources (`ai.cattle.io/v1alpha1`, namespace
`cattle-ai-agent-system`): a system prompt plus one MCP server (`mcpURL`, `authenticationType` NONE / RANCHER / BASIC / OAUTH2),
optional `humanValidationTools`. Its parent agent routes each request to a child by `description`. So the new agent
needs **no code in rancher-ai-agent**, and nothing in the harness: it is an `AIAgentConfig` resource kept in its own
repository, [rancher-harness-ai-agent](https://github.com/torchiaf/rancher-harness-ai-agent) (`kubectl apply -f
aiagentconfig.yaml`), like a configuration:

```yaml
apiVersion: ai.cattle.io/v1alpha1
kind: AIAgentConfig
metadata: { name: rancher-harness, namespace: cattle-ai-agent-system }
spec:
  displayName: Rancher Harness
  description: Implements GitHub issues of Rancher projects end to end with a pipeline of AI agents …
  enabled: true
  authenticationType: NONE
  mcpURL: http://rancher-harness.rancher-harness.svc.cluster.local:80/mcp
  humanValidationTools: [startRun, rerunRun, cancelRun]
  systemPrompt: |
    … getPipeline first; startRun once, with the inputs by key and only the steps the user named in `enabled` (matched
    by agent title and description); the run link as the first thing; follow with waitForRun (HTML updates), hand over
    after 7 calls; `from` to run again; on a tool error say it once and do not retry …
```

### Example

```http
POST /api/v1/runs
{ "inputs": { "issue": "https://github.com/rancher/rancher-ai-ui/issues/366",
              "designLinks": ["https://www.figma.com/design/…?node-id=2738-4751"] },
  "enabled": { "test": false, "deploy": true },
  "callbackUrl": "https://caller.example/hooks/harness" }

→ 202 Accepted
{ "id": "20261203-…", "status": "running",
  "links": { "self": "/api/v1/runs/20261203-…", "events": "/api/v1/runs/20261203-…/events",
             "dashboard": "/#/runs/20261203-…" } }

POST /api/v1/runs
{ "from": "20261203-…", "enabled": { "publish": false } }      → a new run with the same inputs, without the Publisher
{ "from": "20261203-…", "enabled": { "memory": false } }       → the same, without the memory built-in step

GET /api/v1/runs/20261203-…/result
→ { "status": "passed", "summary": "…", "steps": { … },
    "outputs": { "publish": { "pullRequest": { "url": "https://github.com/rancher/rancher-ai-ui/pull/456", … } }, … } }
```

In the cluster the same calls go through Rancher:
`https://<rancher>/k8s/clusters/<cluster-id>/api/v1/namespaces/rancher-harness/services/http:rancher-harness:80/proxy/api/v1/…`

### Known issues on the caller's side (rancher-ai-agent)

- **A broken chat history.** When a tool call is left without a result (e.g. a confirmation that was never answered),
  every later message in that chat fails with Bedrock's `tool_use ids were found without tool_result blocks`. A new chat
  works. To be fixed in rancher-ai-agent: close every interrupted tool call with a result.
- **MCP servers with parameter headers.** Since `v1.2.0-alpha.6` ("Migrate to MCP v2"), rancher-ai-agent speaks MCP
  `2026-07-28` but calls each tool on a new connection without listing it first, so it never sends the `Mcp-Param-*`
  headers that servers marking parameters `x-mcp-header` require – e.g. GitHub's MCP server rejects
  `owner` / `repo` tools with `400 header mismatch`. The harness's MCP endpoint does not use such headers and is not
  affected; `v1.2.0-alpha.5` is the last version without the problem.
