# algo-economic-stress-terminal

A dense quantitative finance terminal for agent-based market simulation, bonding-curve mechanics, transaction taxes, live Monte Carlo collapse-risk estimates, and interactive shock testing.

## Layout

- `client/`, `server/`, `shared/` — the terminal app (Vite, Drizzle)
- `drizzle/` — database migrations and schema
- `patches/` — dependency patches
- `template.json` — template configuration
- `external_data_notes.md`, `reference-review.md`, `verification-notes.md`, `todo.md` — notes and task list
- `package.json`, `pnpm-lock.yaml`, `vite.config.ts`, `vitest.config.ts`, `tsconfig.json` — tooling and tests
