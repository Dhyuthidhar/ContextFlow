# Codebase audit: ContextFlow

Audit date: 2026-12-07. Commit audited: `main` 9e27707. Mode: SOLO (the CTO builds end to end). Read-only: only files under `docs/` were written.

## What was read

| Source | Read | Note |
|---|---|---|
| Confluence | 2 pages | "Project map and team directory" (19366033) and "Requirement answers: ContextFlow" (19562921). No other ContextFlow page exists, so there are no spec or architecture pages to outrank the repo. |
| Project `CLAUDE.md`, `.claude/`, `DECISIONS.md` | 0 lines | None of them exist in this repo. The project has no written rule file of its own. |
| Playbook template `CLAUDE.md` | 210 lines | Plus `.claude/rules/stack-python.md` (48), `security.md` (123), `architecture.md` (107). Read from the template repo to compare. |
| `README.md`, `docs/product/` spec (219), `docs/audit/` (5 files, 2,336 lines, skimmed not re-verified), plan and ADR-001 (from PR #3 branch) | yes | |
| CI, test script | `.github/workflows/ci.yml`, `run_tests.sh` in full | No hooks, no commit lint, no local gate script. |
| Jira CON | JQL | 165 imported items To Do, plus CON-1, CON-2 (default samples) and CON-3 (set-up checklist). Nothing in progress, no bugs. |

## Inventory

| Item | Value | Source |
|---|---|---|
| Size | about 3,650 lines Python, 2,200 TS/TSX, 489 SQL | `git ls-files` |
| History | 34 commits, 2026-02-21 to 2026-12-06; 3 PRs (1 merged, 2 open) | `git log`, `gh api` |
| Backend | Python, CI pins 3.11; supabase 2.3.4, openai 1.12.0, pydantic 2.6.1, asyncpg 0.29.0, pgvector 0.2.4, pypdf 6.21.4, pytest 9.0.3 | `backend/requirements.txt`, `ci.yml` |
| Frontend | Next.js 15.5.29, React 18, TypeScript 5, `@supabase/supabase-js` ^2.97 | `frontend/package.json` |
| Data | Supabase Postgres with pgvector: 9 tables, 5 migrations, RLS on, one Storage bucket | `supabase/migrations/001`-`005` |
| Providers | Supabase, OpenAI (embeddings), Together AI (extraction agents) | `backend/.env.example`, `together_client.py:19` |
| Entry points | Browser app; MCP server `python -m mcp_server.server` (6 tools); `backend/cf.py` CLI; `backend/health_check.py`; `setup_cf.sh` | files named |
| Environments, deploy | None defined. No Dockerfile, no deploy workflow. Runs locally. CI only. | repo tree |
| Target (not built) | Railway, Railway Postgres + pgvector, Buckets, Google OIDC | ADR-001, PR #3 |

## Module map

Candidate Jira Modules for existing code. "Cross" counts imports of another backend module (not `utils`).

| Module | Folder | Lines | Public interface | Imports from other modules | Cross |
|---|---|---|---|---|---|
| mcp_server | `backend/mcp_server` | 692 | 6 tool handlers: `handle_create_project`, `handle_upload_document`, `handle_analyze_project`, `handle_list_projects`, `handle_get_principles`, `handle_query` (`tools.py:29-258`) | `file_processing` x2 (`tools.py:106,107`), `learning_engine` (`:151`), `orchestrator` (`:259`), `utils` | 4 |
| file_processing | `backend/file_processing` | 319 | `clean_extracted_text`, `extract_text_from_storage`, `process_and_store_chunks` | `utils` only | 0 |
| learning_engine | `backend/learning_engine` | 853 | `run_learning_engine`, agents, synthesizer, document router | `utils` only | 0 |
| orchestrator | `backend/orchestrator` | 433 | `orchestrate_query`, intent classifier, storage1 and storage2 queries | `utils` only | 0 |
| utils | `backend/utils` | 317 | config, embeddings, Supabase client, errors | none | 0 |
| frontend | `frontend/` | 2,194 | 6 pages, 5 API routes | none in code; calls Python by spawning a process | n/a |
| agents, mcp_config | `backend/agents` (no .py files), `backend/mcp_config` (JSON and README) | 0 | none | none | 0 |

Result: 4 cross-module imports, all from the single entry module `mcp_server`. Nothing imports `mcp_server`. Every module imports `utils` and reaches Postgres through the shared Supabase client, so there is one shared database and no module-owned schema.

Events: there is no event bus. Nothing emits or listens.

## Diagrams

Drawn from imports and routes, with `[read]` / `[inferred]` marked on each line.
- C4 context: `docs/architecture/c4-context.md`
- C4 container: `docs/architecture/c4-container.md`
- Use cases, one subgraph per module: `docs/architecture/use-cases.md`

## Rules comparison

The project has no rule file, so its "own rules" are what CI enforces and what the spec and audit docs state. Where the project has no rule, the recommendation is to adopt the playbook rule for **new** code only.

| Area | Project today | Nearest playbook rule | Agree? | Recommendation |
|---|---|---|---|---|
| Merge gate | CI on PR and push to main (`ci.yml`); no branch protection, no ruleset | Required checks and review | No, CI exists but nothing forces it | Turn on protection for `main`, `staging`, `dev` (yours to do). Not a rule conflict. |
| Review | None enforced | Second reviewer, or in SOLO the `pr-reviewer` report plus CI | Compatible with SOLO | Keep SOLO: CI plus the read-only reviewer report |
| Python tests | `./run_tests.sh`, `pytest -m "not live_integration"` in CI | Tests per module | Yes | Keep project's rule |
| Dependency scan | `pip-audit --strict`, `npm audit --audit-level=high` | `dependency-audit.yml` | Yes | Keep |
| Secret scan | gitleaks in CI | gitleaks config | Yes | Keep. Add the playbook `.gitleaks.toml` if wanted. |
| Frontend gate | typecheck, lint with zero warnings, build | lint, type-check, build-check | Yes | Keep |
| Commit format | Mixed: `fix:`, `feat(task-0.5b):`, `chore(ci):`, `Perf:`, `UI:`; no issue numbers | `type: description (#issue)`; types feat, fix, docs, test, chore | No | **Conflict is small.** Adopt the playbook format from the next commit; do not rewrite history. Add `ci`, `perf`, `ui` to allowed types only if you want them (override needs a DECISIONS entry). |
| PR title | `PR 1: ...`, `PR 2A: ...`, `Docs: ...` | `[Module] Feature Name: Specific Task` | No | Keep the project's `PR n` scheme for the V1 sequence in the spec, or move to the playbook form. Decision 3. |
| Task tracking | Jira CON, imported; GitHub issues exist (2 PR-like items) | Jira only; GitHub mirrors | Yes | Keep |
| Docs per module | none | README.md + TECHNICAL.md per new module | No | Write only for modules touched or built next; D-12 |
| Module isolation | `mcp_server` calls 3 modules | Modules never import each other | No | Decision 4 |
| Schema ownership | one shared DB, any module reads any table | module owns its schema | No | V1 plan introduces per-module ownership. Keep as is until then. |
| Auth and tokens | none (fixed user id) | HttpOnly cookies, role dependency helper | No (nothing to compare) | Covered by the V1 plan's auth module |
| Migrations | forward only | every migration has a tested rollback | No | New migrations get a rollback. Old five are grandfathered (D-13). |
| Layering | services call DB client directly | endpoint, service, DB | No | New V1 code follows playbook layers. Old code grandfathered (D-15). |
| Logging | `logger.error("%s", exc)`, no `exc_info` | `logger.error(..., exc_info=True)`, never print | Partly | New code follows the playbook (D-09). CLI printing excepted (D-11). |

## Debt baseline

19 entries in `docs/known-debt.md`: 3 High (no auth, single-UUID RLS, service-role key in app), 6 Medium, 6 Low, 4 Info. No hardcoded secrets, no PII logging, no SQL concatenation and no browser token storage were found. All entries are grandfathered as of 2026-12-07.

## Gates: what actually stops a bad merge

- Branch protection on `main`: **none** (`gh api .../branches/main/protection` returned 404 "Branch not protected"). Repository rulesets: none (empty list). `staging` and `dev` were created on 2026-12-06 and are also unprotected (not re-queried, same repo settings; confirm).
- So the CI is a signal, not a gate. Anyone with write access, which today is only you, can merge or push to `main` with a red CI.
- CI does run: workflow runs are visible on `codex/contextflow-pr2a-design-system` (mix of success and failure). Three jobs: backend (Python 3.11, `pip check`, `pip-audit --strict`, `./run_tests.sh`), frontend (`npm ci`, two audits, typecheck, lint with zero warnings, build with dummy env), secrets (gitleaks, full history).
- CI triggers on pull requests and pushes to `main` only. A push to `dev` or `staging` without a PR runs nothing.
- Test state: I could not run the suite here. This session has Python 3.13 and none of the pinned packages (`ImportError: cannot import name 'create_client' from 'supabase'`, collection stops at `test_query_contract.py` and `test_upload_contract.py`). That is an environment gap, not evidence of a test failure. The suite lives in `backend/tests` (6 files, 569 lines, 10 `live_integration` tests deselected in CI). There is no frontend unit test run in CI, only typecheck. Playwright config exists (`frontend/playwright.config.ts`) and is not in `ci.yml`.
- Documented gates that cannot run: the plan doc says PR 1 is open, but it is merged (9e27707): the plan is stale. `RUN_LIVE_INTEGRATION=1` tests need live Supabase and provider keys that CI does not have.
- Playbook workflows (commit-message-check, label-enforcement, documentation-check, migration-drift) are **not** installed in this repo.

## Hotspots (90 days)

The repo is only 9 months old and the last 90 days hold the PR 1 work. Most-changed files (changes in the window): `backend/tests/conftest.py` (3), then 2 each for `frontend/package.json`, `frontend/app/api/upload/route.ts`, `frontend/app/api/analyze/route.ts`, `backend/tests/test_upload_contract.py`, `test_query_contract.py`, `test_mcp_contract.py`, `backend/mcp_server/tools.py`, `README.md`, `.github/workflows/ci.yml`. Counts are small, so treat them as a pointer to where PR 1 hardened the API bridge, not as a trend. Largest by size: `learning_engine` (853) and `mcp_server` (692).

Open bugs by module: no Bug issues in Jira CON and none in GitHub Issues. The only open GitHub items are PR #2 (design system, label `design-qa-required`) and PR #3 (architecture docs). Known defects are in `docs/audit/AUDIT_REPORT.md` and have not been moved into Jira.

## Recommendations, ordered by risk

1. Turn on branch protection for `main`, `staging`, `dev` with the three CI jobs required, and leave bypass to yourself only. Until then CI is advisory.
2. Do not put real or other people's documents in the system until auth and per-user RLS exist (D-01 to D-03). The service-role key and the fixed user id mean there is no isolation.
3. Fix the upload path before any other feature: validate type, size and content at the route (D-04) and stop spawning Python per request (D-05). Both sit inside PR 2 to PR 3 territory of the spec.
4. Move the 5 `docs/audit` findings that are still open into Jira as Bugs, so "open bugs by module" has a source.
5. Install the playbook's commit and PR title checks, or decide to keep your own format. Pick one.
6. Run the suite in a Python 3.11 environment once, locally, and record the result. This audit could not.
7. Add a rollback script to every new migration from now on.
8. Refresh the plan doc: PR 1 is merged, PR 2 and 3 are open. Change in the doc, not in Jira, per the source-of-truth rule.
9. Add READMEs for modules only when you touch them.

## Decisions for the CTO

1. Branch flow: is it `dev`, then `staging`, then `main`? (Recorded as "to confirm" in the project directory.)
2. Who may bypass branch protection on `main`: nobody, or you only?
3. PR titles: keep `PR n: ...` for the V1 sequence, or switch to `[Module] Feature: Task`?
4. Is `mcp_server` an entry layer allowed to call the other modules (override of Rule 2 with a DECISIONS entry), or should those 4 calls go through an interface?
5. Commit types: add `ci`, `perf`, `ui` to the allowed list, or hold to feat, fix, docs, test, chore for new commits?
6. Is the CLI `print` in `backend/cf.py` an accepted exception?
7. Do the old migrations 001 to 005 stay without rollbacks (grandfathered)?
8. Are the 19 debt entries accepted as the grandfathered baseline as of 2026-12-07?
9. Should the playbook workflows (commit message, labels, documentation, migration drift) be copied into this repo?

## Proposed DECISIONS.md entries (not written, waiting for approval)

- 2026-12-07: Grandfather the 19 entries in `docs/known-debt.md` as of this audit. New violations block.
- 2026-12-07: Keep the existing CI (`ci.yml`) as the test and security gate. Playbook workflows are added only where they do not duplicate it.
- 2026-12-07: SOLO mode. CI plus the read-only reviewer report stand in for the second human reviewer.
- 2026-12-07: `mcp_server` allowed to call `file_processing`, `learning_engine` and `orchestrator` (only if you answer yes to decision 4).
- 2026-12-07: CLI printing in `backend/cf.py` excepted from the no-print rule (only if you answer yes to decision 6).
- 2026-12-07: Old migrations 001 to 005 have no rollback and stay as is. New ones need one (only if you answer yes to decision 7).

## Hand-off

Nothing here is published. Run `confluence-doc-sync` from a writer session to publish this report and the three diagram files to Confluence. After you answer the decisions above I can write the DECISIONS.md entries.
