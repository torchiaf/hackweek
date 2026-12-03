# Rancher Harness

Project link: https://hackweek.opensuse.org/26/projects/liz-ai

A reusable AI harness for building Rancher: hand it a GitHub issue (plus optional Figma
links) and it runs specialised agents that analyse, design, implement and test the change, looping until the tests pass,
with a live dashboard. The project now lives in two repositories:

- **[torchiaf/rancher-harness](https://github.com/torchiaf/rancher-harness)** – the harness: LangGraph.js orchestrator,
  dashboard, CLI, bundled tools, Docker image and Helm chart for Rancher.
- **[torchiaf/rancher-ai-ui-harness-config](https://github.com/torchiaf/rancher-ai-ui-harness-config)** – the configuration
  that implements issues of [rancher/rancher-ai-ui](https://github.com/rancher/rancher-ai-ui): pipeline, agents and MCP
  servers.

Hack Week notes: [docs/research.md](./docs/research.md), [docs/frameworks.md](./docs/frameworks.md).

## Built-in agents

Besides the agents of a configuration, the harness has **built-in agents** of its own, in its
[`builtins/`](https://github.com/torchiaf/rancher-harness/tree/main/builtins) folder. They have the same shape as a
configuration's agents (`agents/<name>/agent.json` + `SKILL.md`), and `builtins.json` attaches each one to a phase of
every run. So every pipeline runs them, whatever its configuration, and no configuration needs to declare them.

- They run with the run's runner (Copilot, Claude), like any agent, and are shown like any step: in their own
  **Builtin** column of the run graph (logs, prompt, artifact), tagged *builtin* on the Pipeline and Agents pages.
- They are switched like any agent: their `Enabled` setting on the Agents page, and the run's `enabled` (the Agents
  selection of the New-run form, the REST API and MCP). A disabled one does not run and no LLM is called.
- They never change a run's result, and a configuration cannot reuse their names.
- They are configuration only: the engine has no code for any of them. A built-in can declare a `state` document,
  kept across runs, that its agent updates in place (saved only when it succeeds, never emptied), and `shares: steps`
  to put that document into the prompt of every step of the next runs, below a `shareNote` that says how to read it.

The first one is **Memory** (`state: MEMORY.md`, `shares: steps`), run after each run (phase `after`, also when the run
failed). Its `SKILL.md` makes it read what happened – what made a failing test pass after a rerun, the user's prompts,
the patterns of the change – and keep those lessons in `MEMORY.md`, merged and up to date. Because the document is
shared, every agent of the next runs reads it: the agents know about memory only through their prompt. Its **Level**
setting (1 very little, 2 normal, 3 complete – the default) says how much it keeps.

## Collaborators

- Francesco Torchia - [@torchiaf](https://github.com/torchiaf)
