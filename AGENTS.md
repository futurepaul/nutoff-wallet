# Repository Guidelines

## Project Structure & Key Modules
The CLI and MCP server are intentionally colocated under the repository root to match Bun's module resolution. `index.ts` is the `cashu` bin entry and wires the workflow defined in `service.ts`, while `cli.ts` holds the command surface and shared argument parsing. `mcp-server.ts` exposes the Model Context Protocol server backed by the same wallet service. Wallet persistence helpers and schema live in `db.ts`. Tests currently ship as `library.test.ts`; feel free to mirror that pattern for new suites. Runtime settings belong in `example.env`, and the default SQLite file (`wallet.sqlite`) is created beside the sources unless `CASHU_WALLET_DB` is set.

## Setup & Core Commands
Run `bun install` before your first build. CLI help is available through `bun run index.ts --help`, and typical wallet flows (e.g., `get-balance`, `mint`) should be exercised through that entrypoint during development. Use `bun run mcp-server.ts` to start the MCP transport for ContextVM integration. Code formatting is enforced via `bun run format`, which wraps Prettier 3 - run it before opening a PR.

## Coding Style & Naming Conventions
Target modern TypeScript with ECMAScript modules (`type: module`). Prefer named exports over default exports when adding shared utilities. Follow Prettier defaults (2-space indentation, 100-character lines) and keep async flows promise-based rather than callback-driven. Files and symbols should describe behavior (`createMintQuote`, `WalletService`), and new commands follow the existing kebab-case CLI naming.

## Testing Guidelines
Write tests in Bun's test runner; co-locate them next to the feature using the `*.test.ts` suffix. Run `bun test` for the full suite and `bun test path/to/file.test.ts` when iterating. New features that touch wallet persistence should include at least one integration-style check covering `db.ts` interactions.

## Commit & Pull Request Guidelines
Recent history uses Conventional Commit types with optional scopes (`feat(wallet):`, `chore:`). Match that format, describe the behavior change, and keep the body focused on rationale. Pull requests should link any relevant issues, enumerate testing performed, and include screenshots or CLI transcripts only when they clarify user-facing changes.

## Security & Configuration Notes
Never commit real mint URLs or wallet secrets; rely on `.env` files and document required entries in `example.env`. Confirm that new configuration knobs are read through strongly typed Zod schemas when applicable, and note any migration steps for existing wallets in the PR description.
