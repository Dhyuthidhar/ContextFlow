# Use case diagrams: one subgraph per backend module

Audit date: 2026-12-07. Actors and actions are `[read]` from `backend/mcp_server/tools.py` (tool handlers at lines 29, 59, 141, 183, 220, 258) and the module files. Module names are the existing folders, they are the candidate Jira Modules for the existing code. The planned V1 modules (Gate 0, P0 to P11) are in the plan, not here.

```mermaid
flowchart LR
    dev(["Developer / CTO"])
    mcpc(["MCP client"])
    ext_openai(["OpenAI"])
    ext_together(["Together AI"])

    subgraph M1["mcp_server"]
        a1["create_project"]
        a2["upload_document"]
        a3["analyze_project"]
        a4["list_projects"]
        a5["get_principles"]
        a6["query"]
    end

    subgraph M2["file_processing"]
        b1["Clean extracted text (extractor)"]
        b2["Chunk and store chunks (chunker)"]
        b3["Embed chunks"]
    end

    subgraph M3["learning_engine"]
        c1["Route document by type (document_router)"]
        c2["Run extraction agents (agents)"]
        c3["Vote and merge model results (extraction_strategy)"]
        c4["Synthesize principles (synthesizer)"]
    end

    subgraph M4["orchestrator"]
        d1["Classify intent and detect project"]
        d2["Search document chunks (storage1)"]
        d3["Search principles and related categories (storage2)"]
    end

    subgraph M5["utils (shared)"]
        e1["Config and env"]
        e2["Supabase client"]
        e3["Embeddings"]
        e4["Error helpers"]
    end

    dev --> a1 & a2 & a3 & a4 & a5 & a6
    mcpc --> a1 & a2 & a3 & a4 & a5 & a6
    a2 --> b1 --> b2 --> b3
    a3 --> c1 --> c2 --> c3 --> c4
    a6 --> d1 --> d2
    d1 --> d3
    b3 --> ext_openai
    c2 --> ext_together
    d2 --> ext_openai
    b2 & c4 & d2 & d3 --> e2
    b3 & d2 & d3 --> e3
```

`agents/` (backend) holds no Python files today. `mcp_config/` holds client config JSON and a README, no code.
