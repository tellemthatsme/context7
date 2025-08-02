# CRUSH.md

Build/lint/test
- Prereq: Bun or Node 18+, pnpm; possible workspaces
- Install: pnpm install
- Build: pnpm -w build | pnpm --filter <pkg> build
- Lint/format: pnpm -w lint | pnpm -w format
- Typecheck: pnpm -w typecheck
- Test: pnpm -w test (Vitest) | watch: pnpm -w test:watch
- Single test: pnpm --filter <pkg> vitest run packages/<pkg>/tests/<file>.test.ts -t "name"

Code style
- Imports: ESM; order builtin, external, @context7/*, relative; path aliases if configured
- Style: Prettier; 2-space, semicolons, trailing commas
- Types: strict TS; explicit public types; avoid any; narrow unknown
- Errors/async: propagate with cause; handle timeouts/retries for network stores
- Testing: mock Upstash/network; deterministic seeds for embeddings
- Cursor/Copilot: none upstream; keep ≤30 lines
