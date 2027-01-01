# Animation Playground

Portable static HTML/CSS/JS animation reference; native and Motion studies remain standalone. Read [README](README.md), [architecture](docs/architecture.md) and a similar recipe; follow [recipe contract](docs/recipe-contract.md), [theming](docs/theming.md), [skill routes](docs/skills.md) and [Git workflow](docs/git-workflow.md). Respect skill invocation restrictions. Read `src/theme.mjs` for palette/export work and `src/collections.mjs` for discovery metadata.

- Keep recipe IDs stable (URLs, saved items, filenames, agent briefs); coordinate migrations. Edit `src/recipes/`, shared demo CSS/runtime, `src/theme.mjs` or `src/collections.mjs`; never hand-edit generated `dist/`.
- Export complete HTML/CSS/JS and metadata: intent, 1–3 collections, complexity, added. Prefer distinct useful studies to recolors. Keep timing, easing, purpose, limits, dependencies and reduced-motion descriptions accurate.
- One source for preview/copied/download HTML: selected palette, styles, resolver, runtime and needed Motion code; links preserve colors. Use semantic tokens; literal palette values only in theme registry. Export aliases scoped to `.animation-theme`, never host globals.
- Start with coherent visible content, native semantics, keyboard/touch, visible focus, cancellation and cleanup. Frequent actions immediate; replay explicit; respect reduced motion. Use bounded platform primitives, not undocumented production components.

Track meaningful work in an issue and focused branch, preserve unrelated edits, push useful checkpoints early. Follow actual Git policy and required checks/approvals.

## Validate

Use pinned pnpm/lockfile: `pnpm install --frozen-lockfile`, `pnpm check`, `pnpm build`, `pnpm test`, `pnpm security`; browser tests need `pnpm exec playwright install chromium`. Inspect compact/expanded previews, reduced motion, keyboard/touch, filtering and replay; verify light/dark/project/custom accents, links, aliases, copied HTML and offline downloads. Shared runtime/theme/build changes affect all exports. Report exact revision and all check outcomes; emulation is not physical-device proof.

Commit no secrets, dependencies, test output or machine config. Follow [deployment guide](docs/deployment.md) within authority; config alone is not proof of live delivery.
