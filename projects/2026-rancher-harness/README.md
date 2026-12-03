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

## Collaborators

- Francesco Torchia - [@torchiaf](https://github.com/torchiaf)
