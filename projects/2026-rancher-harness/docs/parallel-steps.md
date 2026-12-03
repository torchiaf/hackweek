# Parallel steps

Steps of the pipeline that do not depend on each other run **at the same time** – including their LLM calls, also
when every agent uses the same runner (e.g. only GitHub Copilot).

## How it works

- **LangGraph schedules the steps.** The pipeline is a LangGraph graph: each step is a node, `dependsOn` gives the
  edges. In every superstep LangGraph runs all the nodes whose inputs are ready, concurrently. A step that joins several
  branches waits until all of them have finished.
- **Each step is its own agent process.** The runner starts a separate agent CLI per step (e.g. `copilot -p <prompt>`),
  with its own prompt, working directory, settings and MCP servers. Two parallel steps are two independent agent
  sessions, each sending its own requests to the LLM provider – nothing in the harness queues them.
- **The harness only waits for the results.** Each agent writes its artifact; when all the steps of a superstep are
  done, the next ones start with those artifacts as their upstream context.

## Which steps overlap

Only steps with no dependency between them. In the rancher-ai-ui pipeline:

| In parallel | Why |
|---|---|
| Issue Analyst, Jira Analyst | Both start the run; the Figma Designer waits for both |
| Rancher+Liz, Implementer | The test Rancher is prepared while the change is written; the Tester waits for both |
| Publisher, Deployer, Shell Proposer | All three run once the tests pass |

The implement ⇄ test loop is sequential by design: the Tester checks what the Implementer just wrote, and its failures
go back to the Implementer.

## What can still slow parallel steps down

- **Provider rate limits.** All the agent processes use the same account or token (e.g. `GH_TOKEN` for Copilot). Many
  requests at once may be throttled by the provider: calls get slower, but they do not become sequential.
- **Machine resources.** Steps that build or test (`yarn build`, Cypress) share the CPU and memory of the same machine
  or pod. The LLM calls are cheap; the tools they run are not.
- **A shared checkout.** Parallel steps work in the same checkout of the target repository, so only one of them should
  change it – the others only read it (e.g. the Publisher pushes it, the Deployer builds it, the Shell Proposer reads it).
