# C4 container: ContextFlow (as the code works today)

Audit date: 2026-12-07. No Dockerfile, Procfile or deploy config exists in the repo, so deploy targets are `[inferred]` as "run locally". The CI runs on GitHub Actions and does not deploy.

```mermaid
flowchart LR
    browser["Browser"]
    mcpclient["MCP client<br/>Claude Code / Windsurf"]
    cli["cf CLI<br/>backend/cf.py [read]"]

    subgraph next["Next.js 15.5 app (frontend/) [read: package.json]"]
        pages["Pages<br/>/, /projects, /projects/new, /projects/[id],<br/>/projects/[id]/upload, /principles"]
        api["API routes<br/>/api/upload, /api/analyze, /api/query,<br/>/api/parse-pdf, /api/projects/[id]"]
        sbclient["lib/supabase.ts (anon key)<br/>lib/supabase-admin.ts (service key)"]
    end

    subgraph py["Python 3.11 backend (backend/)"]
        mcp["mcp_server<br/>server.py, tools.py (6 tools)"]
        fp["file_processing<br/>extractor, chunker"]
        le["learning_engine<br/>engine, agents, synthesizer, document_router"]
        orch["orchestrator<br/>intent classifier, storage1/2 query"]
        utils["utils<br/>config, embeddings, supabase_client, errors"]
    end

    db[("Supabase Postgres + pgvector<br/>9 tables, 5 migrations, RLS on")]
    store[("Supabase Storage bucket<br/>migration 004 [read]")]
    openai["OpenAI embeddings"]
    together["Together AI"]

    browser --> pages
    pages -->|"direct table reads and writes"| sbclient
    pages --> api
    api -->|"spawn python -m mcp_server.server<br/>JSON over stdin/stdout [read: api/*/route.ts]"| mcp
    mcpclient -->|"stdio MCP"| mcp
    cli --> orch
    mcp --> fp
    mcp --> le
    mcp --> orch
    fp --> utils
    le --> utils
    orch --> utils
    mcp --> utils
    sbclient --> db
    utils --> db
    utils --> store
    utils --> openai
    le --> together
    orch --> openai
```

Notes
- The API routes start a new Python process on every request (`spawnSync` in `api/upload` and `api/analyze`, `spawn` in `api/query`). `[read]`
- The browser talks to the database directly from pages, bypassing the Python backend. `[read: see known-debt D-07]`
- `cf.py` calls `orchestrator.orchestrate_query` (`backend/cf.py:201`) `[read]`.
