# TODO

## Project future (decide first)

- **Rethink whether oh-my-models is still needed (Dec 12, 2026).** OpenCode 2 is out, and the daily setup now uses oh-my-opencode-slim instead of this plugin. Decide whether to port it to OpenCode 2, fold what's useful into the oh-my-opencode-slim setup, or archive the repo. Hold new feature work and the items below until this is settled.

## Revisit later (Dec 12, 2026)

- **Dependabot #2: `@types/node` 22.19.19 -> 26.6.11 (major).** Held. Node typings should track the oldest supported Node runtime; v26 would expose APIs that don't exist on Node 22 and could mask compatibility bugs. Revisit when the minimum supported Node version is raised. The `^22` range in `package.json` is unchanged.
- **`cross-spawn` advisories (1 critical, 2 high; Windows-only command/argument injection).** The only fix is `cross-spawn` 8.x, a major that requires Node >= 22.13. It is pulled in by `eslint` (dev only) and `@opencode-ai/plugin > @opencode-ai/sdk` (runtime). Not overridden to avoid breaking older Node versions. Revisit when `@opencode-ai/sdk` or `eslint` upgrade it, or when Node 22.13+ is the minimum.
- **`effect` / `zod` / `toml` overrides.** `@opencode-ai/plugin` pins `effect` (4.0.0-beta.83) and `zod` (4.1.8) exactly, so we override them to patched versions. Remove the overrides once the plugin ships fixed pins. `effect` is a beta release; re-check the plugin tools still load after plugin upgrades.
- Five `@typescript-eslint/no-explicit-any` lint warnings remain (`src/index.ts`, `src/cli/interactive.ts`); they need proper plugin types.
- A `bun audit` CI step was skipped: findings remain (cross-spawn), and advisory feeds change daily, which would make CI flaky.
