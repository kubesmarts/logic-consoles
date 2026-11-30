# Contributing

## Build and test

From `authoring-console/`, run `npm ci`, `npm run lint`, `npm run typecheck`, `npm test` and `npm run build`. For browser changes, install Chromium with `npx playwright install chromium`, run `npm run test:e2e` and attach relevant UI evidence.

## Pull requests

Start from an issue and use a Conventional Commit PR title. Answer the three template questions: why is the change needed, what changed, and how did you verify it? Link the issue with `Fix:` when the PR completes it, or `Refs:` for partial umbrella work. Add user-facing changes to [CHANGELOG.md](CHANGELOG.md). See the [shared contribution guide](https://github.com/kubesmarts/logic-agents/blob/main/CONTRIBUTING.md) and the [repository instructions](AGENTS.md).
