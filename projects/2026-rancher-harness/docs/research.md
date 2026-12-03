# Rancher ecosystem analysis

What the agents need to know about the code they change. Collected on 2026-12-01.

## Rancher AI UI – `rancher/rancher-ai-ui`

> `rancher-sandbox/rancher-ai-ui` now redirects to `rancher/rancher-ai-ui` (Apache-2.0).

| Topic | Facts |
|---|---|
| Stack | Vue 3 via `@rancher/shell` (3.x), TypeScript, Vuex stores, Composition-API composables, Node ≥ 24 |
| Package | Single extension `pkg/rancher-ai-ui/` – Rancher Prime only, Rancher ≥ 2.13, ui-extensions `>= 3.0.0 < 4.0.0` |
| Entry | `index.ts` registers the product, routes, the `ChatComponent` (async `pages/Chat.vue`), a header action (Alt+K) and dashboard stores |
| Chat panel | `handlers/chat.ts` opens the chat as a right-hand window-manager panel |
| Agent transport | WebSocket `v1/ws/messages` and REST `v1/api` in namespace `cattle-ai-agent-system` (`product.ts`) |
| Layout | `components/{agent,console,context,header,history,message,panels,popover,toggle,tools}`, `pages/`, `dialog/`, `handlers/`, `composables/use*Composable.ts`, `store/`, `utils/`, `l10n/en-us.yaml`, `types.ts` |
| Imports | `@shell/...` for the shell, `@components/...` for Rancher components (`RcButton`, `RcDropdown`, `Card`…) |
| i18n | Nested YAML under `ai.` in `l10n/en-us.yaml`, linted by `yarn lint-l10n` |

### Commands

```bash
yarn install
API=https://<rancher> yarn dev          # https://localhost:8005
yarn lint                               # eslint --max-warnings 0 .
yarn lint-l10n                          # yamllint l10n/en-us.yaml
yarn test        / yarn test:ci         # Jest 30 + @vue/test-utils, tests in __tests__/
yarn build-pkg rancher-ai-ui
yarn cypress:run / yarn e2e             # @rancher/cypress (rancher-cypress)
```

### Tests

- **Unit**: Jest, `**/__tests__/**/*.test.ts`, colocated with components, stores, composables and utils.
- **E2E**: Cypress (`@rancher/cypress`).
  - Page objects live in `cypress/e2e/po/*.po.ts`, fixtures in `cypress/e2e/blueprints/`, and specs in `cypress/e2e/tests/features/<area>/*.spec.ts`. Some features also have a `test-plan-*.md`.
- **CI** (`.github/workflows/tests.yaml`) runs four jobs: lint, i18n, unit and e2e.
  - The e2e job builds the package, installs Rancher on k3s (`install-rancher-helm.sh`), deploys the agent with a mock LLM (`deploy-rancher-ai.sh`), registers the extension, and then runs Cypress.
- **Prior art**: the repo already runs agentic GitHub workflows (gh-aw): `e2e-automation-plan`, `spec-writer`, `spec-fixer`, `spec-verifier` and `spec-runner`. The tester agent follows the same writer → verifier idea.

### Conventions from recent PRs and issues

- PR titles are plain imperative sentences ("Support delete actions"). Bodies start with `Fixes https://github.com/rancher/rancher-ai-ui/issues/<n>`, then a summary and screenshots. PRs carry no labels.
- **Feature footprint** (PR #342):
  - the component and its `__tests__`
  - `utils/*` and their tests
  - `types.ts` and `l10n/en-us.yaml`
  - a Cypress page object, a spec and a blueprint
  The implementer skill mirrors this footprint.
- Issues are short, with checklists or repro steps, and often link `rancher/rancher-ai-agent` issues. **None of them link Figma**: design context comes as pasted screenshots. That is why the Figma agent is *optional*.
- There is no `AGENTS.md`, `CONTRIBUTING.md` or PR template. `rancher-harness install` adds the skills and the agent file.

## Rancher Dashboard – `rancher/dashboard`

- Extensions consume `@rancher/shell` (the dashboard's `shell/` folder). Rancher components are exposed as `@components/*`.
- The root `AGENTS.md` (also copied as `CLAUDE.md` and `GEMINI.md`) is a good model:
  - Composition API, block order script → template → style, and `<style lang="scss" scoped>`.
  - Use the store's `findAll`, `find` and `findPage` actions rather than raw requests.
  - Work on a branch and never push to `master`.
- Lint uses eslint `--max-warnings 0`, stylelint, `lint:colors` (no hard-coded colors) and `lint-l10n`.
- The Cypress layout `cypress/e2e/{blueprints,po,tests}` is mirrored by the AI UI.

## Rancher Extensions – https://extensions.rancher.io/extensions/next/home

- Extensions are Vue libraries packaged as Helm charts and loaded at runtime. Examples live in `rancher/ui-plugin-examples`.
- Scaffold one with `npm init @rancher/extension@latest my-app` (Node 24) and develop with `API=https://<rancher> yarn dev`.
- The extension API has three groups:
  - **Navigation**: products, `basicType`, `addRoutes`, `configureType`, `virtualType`.
  - **UI extension points**: `addAction`, `addTab`, `addPanel`, `addCard`, table columns.
  - **Components & resources**: reuse shell components and register custom resource views.

## Rancher Storybook – https://rancher.github.io/storybook

- It is a static build with no MCP endpoint: `/mcp` returns 404.
- `index.json` (format v5) lists 353 entries: 284 stories and 69 docs. Each entry is `{type,id,name,title,importPath,componentPath,tags}`.
- **Component paths** come in three styles, which `storybook.ts` normalises to extension import paths:
  - `@/pkg/rancher-components/src/components/...` maps to `@components/...`
  - `@/shell/...` maps to `@shell/...`
  - `@components/...` is kept as it is
- **Documented components**:
  - Components: Alert, ArrayList, Banner, Card, Collapse, KeyValue, Modal, Tab, Table, `Rc*` (RcButton, RcButtonSplit, RcDropdown, RcIcon, RcModal, RcDrawer, RcSection, pills…)
  - Form: Button, Checkbox, Input, LabeledInput, LabeledSelect, Select, ToggleSwitch, RadioGroupButton…
  - Foundations: colors, typography, form validation.
- The official Storybook MCP (`@storybook/addon-mcp`, served at `http://localhost:6006/mcp`) needs a newer Storybook than the dashboard's `vue3-webpack5` 8.4 build. The scout uses it when it's available and falls back to `index.json` otherwise.

## Figma MCP server

- **Endpoints**: remote at `https://mcp.figma.com/mcp`, or the local server in the Figma desktop app (Dev Mode).
- **Read tools the designer agent uses**: `get_metadata`, `get_design_context`, `get_variable_defs`, `get_screenshot` and `get_code_connect_map`.
- **Code Connect** can map Figma components to `@components/Rc*`. That makes design-to-component mapping deterministic.
