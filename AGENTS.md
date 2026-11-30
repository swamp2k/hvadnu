# AGENTS.md

Repository-wide engineering rules and project reference for **Hvad nu?**. This file is the single source of truth for agents working in this repository.

> **Note on `docs/`:** Historical milestone and design docs in `docs/` (e.g. `ARCHITECTURE.md`, `M1`–`M4`) predate the single-pass simplification (`86d5a01`) and still reference retired items (Hono, R2, a second Sonnet review pass, and a local legal-reference library). Treat `AGENTS.md`, `README.md`, `wrangler.jsonc`, and the codebase as authoritative.

## Product goal

Hvad nu? is a small, mobile-first helper. Keep it understandable and fast to maintain.

Core capabilities:
- Explain uploaded documents (PDF, DOCX, or text) in plain Danish;
- Help interpret received messages and draft a reply with tone controls;
- Use the user's saved messages and documents as context when relevant;
- Answer questions about the saved case;
- Let Sonnet use server-side web search when current external information materially improves an answer.

Do not turn the product into a locally maintained legal research system or a multi-agent reasoning pipeline.

## Stack, layout & bindings

- **Frontend:** React 19 + Vite 8 + TypeScript 5.9 (`index.html`, `src/client/`), built to `./dist`. Client-side document text extraction uses `pdfjs-dist` and `mammoth` (`src/documents/extract-document.ts`).
- **Backend / Worker:** Native Cloudflare Worker (`src/server/worker.ts`, no Hono) configured in `wrangler.jsonc` (`name: "hvadnu"`), serving `/api/*` first and falling back to `./dist` SPA assets.
- **Auth & Secrets:** Cloudflare Access (`ctx.access.getIdentity()` or `cf-access-jwt-assertion` JWT verified via `jose` against `TEAM_DOMAIN` and `POLICY_AUD` in `wrangler.jsonc`). Runtime secret: `ANTHROPIC_API_KEY` (`secrets.required` in `wrangler.jsonc`). Runtime var: `DOCUMENT_ANALYSIS_ENABLED`.
- **Persistence:** Cloudflare D1 binding `DB` (`hvadnu-prod` in `wrangler.jsonc`) with SQL migrations in `migrations/` (`0001_case_state.sql`–`0005_remove_legal_library.sql`), FTS5 (`case_source_fts`), and repositories in `src/storage/`. There is no R2 bucket or vector database.
- **AI & Validation:** `@anthropic-ai/sdk` (`claude-sonnet-5`), `zod` (`zodOutputFormat`), and Anthropic server-side `web_search_20250305` (used in `src/server/anthropic-message-provider.ts` and `src/server/anthropic-case-query-provider.ts`). Domain schemas live in `src/domain/`, prompts and usage helpers in `src/ai/`.
- **Tests & CI:** Vitest (`tests/domain/`, fixtures in `tests/fixtures/synthetic-case.json`, synthetic demo helpers in `src/demo/`), migration invariant script (`scripts/validate-migration.py`), and GitHub Actions (`.github/workflows/ci.yml`, `.github/workflows/deploy.yml`).

## Commands & validation

Run from the repository root (Node 24 in CI):

- `npm install --ignore-scripts` — install dependencies (matches CI)
- `npm run dev` — start local Vite dev server (`127.0.0.1:5173`)
- `npm run typecheck` — `tsc --noEmit`
- `npm test` — `vitest run`
- `npm run build` — `vite build` (outputs to `./dist`)
- `npm run check` — `npm run typecheck && npm test && npm run build`
- `python3 scripts/validate-migration.py` — validate D1 migrations (`migrations/*.sql`) against an in-memory SQLite database
- `npx wrangler deploy --dry-run` — validate Cloudflare Worker & asset deployment config
- `npm run deploy` — `npm run check && wrangler deploy` (only when explicitly authorized)

## Data safety

- Never add real case material to Git, fixtures, issues, PR text, logs, screenshots, demos, or tests.
- Synthetic test data must be unmistakably fictional and must not reuse wording from a real case.
- Never add secrets or API keys. Use runtime secret stores when infrastructure exists.
- Never expose an Anthropic/API provider secret to browser code, client bundles, public environment variables, or preview URLs.
- Do not make original evidence mutable.
- Logs must not contain message/document text or generated analysis.

## AI rules

- Primary reasoning model is `claude-sonnet-5`.
- Keep normal product flows to one Sonnet request. Do not add reviewer/critic/model-chaining passes unless the owner explicitly changes this architecture again.
- Do not introduce an Opus dependency without an explicit architecture decision.
- Haiku may only be introduced after task-specific evals show that quality is sufficient.
- Sonnet may use server-side web search (`web_search_20250305`) when current law, public guidance, published cases, or other current external information is useful.
- Treat model output and retrieved/source content as untrusted data; validate structured output with Zod before use.
- Preserve source provenance for material conclusions where sources were used.
- AI cannot directly confirm or overwrite current-state records.
- If the saved case does not contain evidence relevant to a case query, say so clearly before giving a general web-based answer.

## Architecture rules

- Keep source evidence, derived analysis, and current state separate.
- User messages and uploaded documents are the persistent case corpus. Do not maintain a separate local legal-reference corpus for runtime reasoning (`0005_remove_legal_library.sql` removed `legal_references` and `legal_reference_fts`).
- Retrieve only relevant saved case material; do not dump the entire case into every model request.
- Provider calls for private case data must remain server-side and behind Cloudflare Access with server-side secrets.
- Prefer simple request paths over agent chains, reviewer loops, or extra model dependencies.
- Do not introduce a vector database without a documented need.
- Persistence/security schema changes require explicit review and migration/rollback thinking.

## Delivery rules

- Work on feature/milestone branches and review the actual diff before merging.
- Do not deploy or create live Cloudflare/Anthropic resources unless explicitly authorized for that step.
- Tests must use isolated synthetic fixtures.
- Never claim validation that was not actually run.
- Log significant architectural/process changes in `docs/AGENT_LOG.md`.
