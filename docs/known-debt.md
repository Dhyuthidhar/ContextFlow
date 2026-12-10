# Known debt (baseline)

Audit date: 2026-12-07. Branch audited: `main` at 9e27707 plus the docs branch.
Status of every entry: **known and grandfathered**. Old items are tracked, not fixed here. A new violation added after 2026-12-07 blocks the merge.
Method: read-only grep and file reads. Nothing was run against live services. Line numbers are from this commit and will drift.

Playbook BLOCK checks that found nothing:
- Hardcoded secrets: none found in source. The only hit is the placeholder `"unused"` at `backend/tests/conftest.py:21`. CI runs gitleaks (`ci.yml`, `secrets` job). Not proof of an empty history: the scan here covered the working tree only.
- PII or secrets in log statements: none found. Logs use ids, categories and counts.
- Raw SQL concatenation or f-string SQL: none found. Queries go through the Supabase client and RPC functions.
- Auth token storage in `localStorage` or `sessionStorage`: none found, because there is no login at all (see D-01).

| ID | Check | Where | What | Sev |
|---|---|---|---|---|
| D-01 | Security (auth) | `frontend/lib/supabase.ts:8`, `frontend/app/projects/new/page.tsx:54`, `backend/utils/config.py` (`MVP_USER_ID`) | No authentication. Every request acts as one fixed user id from an env var. Fine for a prototype, not for the target. Planned fix: P-AUTH (Google OIDC). | High |
| D-02 | Security (RLS) | `supabase/migrations/003_rls_and_indexes.sql:13-15` and following policies | Row level security is on for 9 tables but every policy is hard-wired to one UUID. It protects nothing across users. | High |
| D-03 | Security (service key in app) | `frontend/lib/supabase-admin.ts:5`, used at `frontend/app/projects/[id]/page.tsx:36-48` and `frontend/app/api/projects/[id]/route.ts:2` | The service-role key bypasses RLS for these reads and writes. Server side only, but it makes D-02 irrelevant for them. | High |
| D-04 | Security (input validation) | `frontend/app/api/upload/route.ts:10-24`, `frontend/app/api/analyze/route.ts:26`, `frontend/app/api/query/route.ts:7` | Routes only check that fields exist. No type, size or content check on uploads (`content` is passed straight to the Python process). Playbook: validate type, size and content. | Medium |
| D-05 | Rule 6 style (runtime coupling) | `frontend/app/api/analyze/route.ts:26`, `frontend/app/api/upload/route.ts:28` (`spawnSync`), `frontend/app/api/query/route.ts:7` (`spawn`) | The web server starts `python -m mcp_server.server` per request. Blocks the Node event loop on upload and analyze. Ties the frontend to a local Python install. | Medium |
| D-06 | Module rule (import) | `backend/mcp_server/tools.py:106,107,151,259` | `mcp_server` imports `file_processing` (2), `learning_engine` (1), `orchestrator` (1) directly, inside functions. Playbook Rule 2 says modules never import each other. `mcp_server` is arguably an entry layer, not a module: decision needed (see audit, decision 4). | Medium |
| D-07 | Frontend rule | `frontend/app/projects/new/page.tsx:52`, `frontend/app/projects/page.tsx:44`, `frontend/app/projects/[id]/upload/page.tsx:64`, `frontend/app/principles/page.tsx:78` | Pages query the database directly. Playbook: API clients handle HTTP, components never know the data source. | Medium |
| D-08 | Frontend rule | `frontend/app/projects/[id]/ProjectActions.tsx:52,100`, `frontend/app/projects/[id]/ProjectHeader.tsx:94`, `frontend/app/projects/[id]/upload/page.tsx:129,139` | Components call `fetch` directly. | Low |
| D-09 | Logging (Python stack rule) | all `logger.error(...)` sites, for example `backend/orchestrator/storage2_query.py:78,111,120,131`, `backend/orchestrator/orchestrator.py:107`, `backend/learning_engine/extraction_strategy.py:35,46,66` | None passes `exc_info=True`, and they log `%s` of the exception. Stack traces are lost. 0 of the error calls use `exc_info`. | Low |
| D-10 | Error handling | 53 `except Exception` sites, most in `backend/health_check.py` (9), `backend/mcp_server/tools.py` (5), `backend/learning_engine/synthesizer.py` (5), `backend/learning_engine/engine.py` (4), `backend/file_processing/extractor.py` (4) | Broad catches. Task 0.5b already replaced silent failures at the LLM-call sites (commit `feat(task-0.5b)`); the rest remain. | Low |
| D-11 | Logging | `backend/cf.py:79-166` (about 30 `print` calls) | Python stack rule says never `print()`. This file is a terminal CLI where print is the output, so the rule probably does not apply. Proposed as an exception, not a defect. | Info |
| D-12 | Documentation | `backend/file_processing/`, `learning_engine/`, `mcp_server/`, `orchestrator/`, `utils/` | No `README.md` or `TECHNICAL.md` in any module (Rule 5). Only `backend/mcp_config/README.md` exists. Playbook says write these only for modules that are touched or built next. | Medium |
| D-13 | Rollback | `supabase/migrations/001` to `005` | No rollback script for any migration (migration rule: every migration has a tested rollback). | Medium |
| D-14 | Dependencies | `backend/cf.py:18` imports `colorama`; `backend/requirements.txt` does not list it (it lists `rich` and `typer`) | The CLI import is guarded by a `try` at line 18; confirm it falls back cleanly. Needs a check, may be a false positive. | Low |
| D-15 | Layer rule | `backend/*/` (all service code) | No separate endpoint, service and data layers. Services call the Supabase client directly. Fits the prototype, will not fit the V1 plan. | Info |
| D-16 | Import hygiene | `backend/orchestrator/storage2_query.py:8`, `orchestrator.py:7`, `intent_classifier.py:6`, `storage1_query.py:6`, `backend/cf.py:12` | `sys.path.insert(...)` hacks instead of a package install. | Low |
| D-17 | Events and constants (Rules 4 and 6) | whole backend | There is no event bus, no events module, no registry and no `core/`. Rules 3, 4 and 6 have nothing to check today. They apply to the V1 build, not to this code. | Info |
| D-18 | Misplaced test file | `backend/mcp_server/test_server.py` | A test sits in the package, outside `backend/tests`, and is not picked up by `./run_tests.sh`. | Low |
| D-19 | Dependency age | `backend/requirements.txt` (`supabase==2.3.4`, `gotrue==1.3.1`, `openai==1.12.0`, `httpx==0.25.2`) | Old pins. CI runs `pip-audit --strict`, so known CVEs would already fail CI. Not run here. | Low |
| D-20 | Invisible AI (screen words), recorded 2026-12-10 | `frontend/app/projects/[id]/ProjectActions.tsx:122,137,144` ("Analyze Project", "Analyzing… (this may take a while)"), `:174-176` ("Query Project", "Ask a question about this project's engineering context", an "Ask" button with a spinner), `frontend/app/projects/[id]/page.tsx:109` ("Analyzed ✓") | The prototype shows a question box, a long "Analyzing" wait and machine-style wording. These break the screen words rule of CON-20261209-29. Not patched: fixed by the screens that replace them. | Low |

Not checked: the 5 documents in `docs/audit/` already list many of these (they predate this audit). Use them to cross-check, not as an authority: they are 2,300+ lines and were not re-verified line by line.
