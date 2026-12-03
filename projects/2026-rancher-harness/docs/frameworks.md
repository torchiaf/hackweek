# Harness frameworks: evaluation and decision

## Requirements

1. **Node.js and TypeScript**, so the team can maintain it.
2. **An orchestrator** that spawns, coordinates and monitors specialised agents, with parallel steps.
3. **An implement ⇄ test loop with a hard cap** on iterations and time. Errors, retries, timeouts and cancellation must be handled.
4. **One skill or config file per agent.**
5. **MCP tools**: GitHub, Figma, Storybook and Playwright.
6. **A dashboard** to monitor runs, logs and errors and to inspect the configuration.
7. **Shareable across the team**: a git repo or npm package with an open-source license.

## Candidates from the TODO

| | LangGraph.js | Beads | Diderot | Polytoken |
|---|---|---|---|---|
| What it is | Low-level agent orchestration runtime (graphs) | Dependency-aware task graph and memory for coding agents (Dolt) | Self-hosted knowledge search over Slack, Notion and agent sessions | Personal coding-agent TUI and daemon |
| Maturity | `langchain-ai/langgraph` 45.6k★ (Python) and `langgraphjs` 3.4k★, MIT, both pushed 2026-12-01 | 29.3k★, MIT, very active | 60★, license not shown | No public repo or license found |
| TypeScript | ✅ native (`@langchain/langgraph`) | Go (npm wrapper) | Go | Unknown |
| Orchestration | ✅ StateGraph, parallel supersteps, fan-in joins, conditional edges | Tracks work only; doesn't run agents | ❌ | Claimed |
| Loop with cap | ✅ conditional edge plus `recursionLimit` | Manual | ❌ | Unknown |
| Retries, timeouts, errors | ✅ per-node `retryPolicy`, `timeout` and `errorHandler` | ❌ | ❌ | Unknown |
| Persistence | ✅ checkpointers (memory, SQLite, Postgres), time travel | ✅ Dolt | Postgres | Unknown |
| Dashboard | LangGraph Studio, plus our own dashboard | CLI only | Admin UI for its own data | TUI |
| MCP | `@langchain/mcp-adapters` | `beads-mcp` | Is an MCP server | Unknown |
| Fit | **Best** | Complementary (task tracking) | Off-target | Too opaque |

## Decision: LangGraph.js

LangGraph gives us exactly the orchestration primitives we need, so we didn't have to reinvent them.

| Need | LangGraph primitive used (`src/graph.ts`) |
|---|---|
| Steps and agents | One `StateGraph` node per agent step, generated from `harness.config.json` |
| Shared context | `Annotation.Root` state (`inputs`, `outputs`, `statuses`, `iteration`, `feedback`, `verdict`). Reducers merge parallel writes. |
| Parallel steps | Same-superstep fan-out (`issue → design ∥ components`) |
| Waiting for all deps | Fan-in join edges `addEdge([design, components], implement)` on the transitive reduction of `dependsOn` |
| Implement ⇄ test loop | A `loop-gate` node with a conditional edge to `implement` (retry), to the steps after the loop (pass, fanned out in parallel) or `END` (exhausted, or pass with no steps after the loop). `recursionLimit` is a second safety net. |
| Retries | Per-node `retryPolicy { maxAttempts: retries + 1 }`; cancellation is never retried |
| Step timeout | Per-node `timeout`, which aborts `runtime.signal`, so the runner kills the agent process |
| Optional steps | Per-node `errorHandler` that turns a failure into `skipped` |
| Cancellation and run timeout | The `signal` passed to `graph.invoke` |
| Persistence | `MemorySaver` checkpointer with `thread_id = run id`, swappable for SQLite or Postgres |
| Visual debugging | `langgraph.json` plus `src/studio.ts`, so the same graph runs under LangGraph Studio |

### What we built on top

LangGraph has no notion of a coding agent, skills or Rancher, so the harness adds:

- **Runners** that execute each node with a real coding agent: GitHub Copilot CLI (`copilot -p`) or Claude Code (`claude -p`). Both already edit files, run shell commands and speak MCP. A `simulate` runner works offline for demos and tests.
- **Skill files** (`agents/*/SKILL.md`) with an output contract (`agent.json`). The contract is validated after every attempt.
- **A file-based run store** (`.runs/<id>/`) with state, an event log, prompts, logs, artifacts and a summary. CI, the CLI, Studio and the dashboard all share it.
- **A local dashboard** with a live graph, the loop indicator, streaming logs, artifacts, prompts and a "New run" form. It needs no LangSmith account.

### Caveats

- LangGraph Studio is a hosted web UI (smith.langchain.com) that connects to the local `langgraph dev` server, and it needs a free LangSmith account. That's why we ship our own fully local dashboard as the primary UI.
- `@langchain/langgraph-cli` currently pulls in a dependency with a high-severity advisory (`extract-zip`, in its `new` scaffolding command). We run it on demand with `npx` and keep it out of `package.json`.
- The nodes call external agents, not LangChain chat models. Token streaming and LLM tracing come from the agent CLI's own logs.

### Next options

- **Beads**: export each run's steps as beads (`bd create`, `bd dep add`, `bd close`), so the team shares a task graph across sessions and agents.
- **`@langchain/mcp-adapters`**: let the orchestrator itself call MCP tools for cheap deterministic steps, such as fetching the issue without spawning an agent.
