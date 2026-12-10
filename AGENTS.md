# plugin.delivery: guidelines for coding agents

plugin.delivery is an index, SDK and gateway for function-calling AI plugins (TypeScript, bun, pnpm workspaces). See README.md for the full description.

## Commands

- `bun install` (or `pnpm install`) installs the workspace.
- `bun run build` runs `scripts/build.ts`: validates every `src/*.json` entry with the market schema and writes `public/index.json` and `public/index.<locale>.json`.
- `bun run test` runs `scripts/test.ts`: schema check plus unique identifiers across `src/`. (`bun test` is bun's own runner, not this script.)
- `bun run lint` lints `scripts/`.
- `bun run format` generates translations and needs `OPENAI_API_KEY`. Never commit a key.
- Package tests: `packages/sdk` and `packages/gateway` each have a vitest suite under `tests/`.

## Layout

- `src/<identifier>.json`: one plugin index entry (72 today). `plugin-template.json` is the starting point.
- `locales/<identifier>.<locale>.json`: per-plugin translations, generated from `en-US`.
- `public/<identifier>/manifest.json`: plugin manifests. `public/index*.json` is generated, do not hand-edit.
- `api/<identifier>/`: Vercel serverless handlers behind manifests. `api/gateway/v1/runner.ts` runs the gateway.
- `packages/sdk` (`@sperax/plugin-sdk`) and `packages/gateway` (`@sperax/chat-plugins-gateway`): workspace packages, not published from this repo.
- `templates/`: six starter plugins. `docs/`: guides and the GitHub Pages site (`docs/index.html`, `docs/CNAME`).
- `plugins/plugin-delivery/skills/add-index-plugin`: Claude Code skill for adding an index entry.

## Rules

- A new plugin needs `src/<identifier>.json`, `locales/<identifier>.en-US.json` and `public/<identifier>/manifest.json`. Identifiers are unique.
- Use real API endpoints and real parameter schemas from the provider's docs. Never put an API key in a manifest or handler; declare it under `settings`.
- Run `bun run build` and `bun run test` before a pull request. Do not edit generated `public/index*.json` by hand.
- Do not change `LICENSE` files. The root license is all rights reserved; the two packages carry their own MIT files.
- Follow the existing code style (`.prettierrc`, `eslint.config.mjs`) and see CONTRIBUTING.md.
- Use background terminals for long commands and close them when done (Codespaces hides agent terminals but they still work).
