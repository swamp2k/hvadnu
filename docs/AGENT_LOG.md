# Agent Log

Chronological log of significant project and architectural changes for **Hvad nu?**.

## 2026-11-30 — Unify agent docs & baseline project state

- **Agent:** Gemini 4 Hydrogen (High)
- **Summary of changes:**
  - Audited `AGENTS.md` (and git history through `86d5a01`) against `package.json`, `wrangler.jsonc`, `.github/workflows/*.yml`, `scripts/validate-migration.py`, `migrations/`, and `src/`.
  - Consolidated `AGENTS.md` as the single source of truth with fact-checked stack, directory layout, bindings (`DB` D1 database, `DOCUMENT_ANALYSIS_ENABLED`, `TEAM_DOMAIN`, `POLICY_AUD`, `ANTHROPIC_API_KEY` secret), and build/test/migration commands.
  - Created `CLAUDE.md` pointing exclusively to `@AGENTS.md`.
  - Created `docs/AGENT_LOG.md` documenting the current baseline.
- **Current project state (verified at `86d5a01`):**
  - Single-pass `claude-sonnet-5` helper on React 19 + Vite 8 + Cloudflare Worker (`src/server/worker.ts`) + Cloudflare Access (`jose`) + D1 (`DB` / `hvadnu-prod`), with server-side `web_search_20250305` on message analysis and case queries.
  - Five D1 migrations (`0001`–`0005`), where `0005_remove_legal_library.sql` removes the retired local `legal_references` / `legal_reference_fts` objects; `python3 scripts/validate-migration.py` passes against all 5 migrations.
- **Gotchas / Decisions:**
  - `docs/ARCHITECTURE.md` and milestone docs `docs/M1-*`–`docs/M4-*` still mention pre-`86d5a01` design items (Hono, R2, second Sonnet review pass, local legal-reference library); left historical docs untouched and added a clear authority note at the top of `AGENTS.md`.
  - `node_modules` is not installed in this worktree, so `npm run check` and `npx wrangler deploy --dry-run` were not executed here.
- **Next steps:**
  - Review and merge `chore/unify-agent-docs` into `main` when ready.
  - Run `npm install --ignore-scripts && npm run check && npx wrangler deploy --dry-run` in an environment with dependencies installed (or let GitHub Actions CI run on PR).
