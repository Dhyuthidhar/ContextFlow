# C4 context: ContextFlow (as the code works today)

Audit date: 2026-12-07. Drawn from code, not from the target design. `[read]` = taken from an import, route or config file. `[inferred]` = taken from a name or a document, not from code.

```mermaid
flowchart TB
    user["Developer / CTO<br/>(single MVP user, no login) [read: MVP_USER_ID]"]
    agentclient["MCP client<br/>Claude Code / Windsurf [read: backend/mcp_config/*.json]"]

    subgraph cf["ContextFlow"]
        sys["Web app + Python backend<br/>learns principles from project documents,<br/>answers queries with them"]
    end

    supa[("Supabase<br/>Postgres + pgvector + Storage [read: supabase/migrations/001-005]")]
    openai["OpenAI API<br/>embeddings [read: backend/utils/embeddings.py, config.py]"]
    together["Together AI<br/>Llama and other models for extraction agents [read: backend/learning_engine/together_client.py:19]"]
    gha["GitHub Actions<br/>CI only, no deploy [read: .github/workflows/ci.yml]"]

    user -->|"browser"| sys
    agentclient -->|"MCP over stdio [read: mcp_server/server.py]"| sys
    sys -->|"SQL, RPC, Storage"| supa
    sys -->|"HTTPS"| openai
    sys -->|"HTTPS"| together
    gha -.->|"runs tests and scans on PR"| sys
```

Target state (Railway, Postgres, Buckets, Google OIDC) is in `docs/architecture/adr/ADR-001-railway-first.md` on PR #3 and is not drawn here.
