# Architecture: ContextFlow V1

Status: draft for CTO review, 2026-12-10. Nothing here authorizes provisioning, migration, deployment or touching live data. Each of those needs its own approval (ADR-001 section 8).

Built from: ADR-001 "Railway-first" (branch `codex/contextflow-v1-architecture-docs`, PR #3, not merged), the V1 implementation plan on the same branch, the V1 spec, the PRD (`docs/product/prd.md`), the requirement review, and the CTO's answers on the Requirement answers page (CON-20261209-1 to -23). Where a newer answer differs from ADR-001, the answer wins and the difference is listed in section 7.

Source tags: [ADR] = ADR-001. [plan] = the implementation plan. [spec] = the V1 spec. [CON-20261209-n] = a CTO answer. [code] = read from the repo today. [proposed] = my design choice, for the CTO to confirm. [open] = not decided.

## 1. What is built

An internal tool for Surviant developers. It stores source documents with immutable versions, records decisions with CTO approval, and gives coding agents current, cited, authorized context. [spec] The platform is a modular monolith: one Next.js application and one Python service, both on Railway. [ADR]

## 2. Decisions in force

| Area | Decision | Source |
|---|---|---|
| Hosting | Railway for the Next.js app and the Python service | [ADR], [CON-20261209-10] |
| Database | Railway PostgreSQL with a verified pgvector image. Supabase is not used. | [ADR], [CON-20261209-10] |
| File storage | Railway Buckets, S3-compatible, private, immutable object keys | [ADR] |
| People sign in | Google Workspace OIDC, company accounts only (@surviant.in), validated hosted-domain claim, stable `sub` as the key | [ADR], [CON-20261209-2] |
| Accounts | No public signup. States: pending, active, disabled. Owner or Admin approves an ordinary employee account. | [ADR], [CON-20261209-23] |
| Organization roles | Owner, Admin, Member. The CTO is the Owner. An Admin may propose a promotion or demotion and the Owner approves. | [CON-20261209-23] |
| Project permissions | Project-specific, including a Reviewer permission that can resolve conflicts but never approve. Exact capabilities of each project role: [open], see section 8. | [plan], [CON-20261209-23] |
| Approval | Only the CTO approves a decision or a change to an approved requirement. | [CON-20261209-15] |
| Agents | An agent token is its own identity, owned by one developer, reaching only that developer's projects. It lasts 30 days and is revocable. The audit trail records the token and its owner. | [CON-20261209-22], [CON-20261209-3], [CON-20261209-18] |
| Account ends | The CTO disables a person in ContextFlow. ContextFlow does not watch Google for deactivations. Sessions are short-lived. | [CON-20261209-18], [ADR] |
| Notifications | In-app inbox and agent checkpoints only. Every project member and every agent in the project is told of a decision change. | [CON-20261209-6], [CON-20261209-16] |
| Conflicts | The system suggests, a person confirms. | [CON-20261209-17] |
| Collisions | First action wins; the second is rejected with a clear message. No locks. | [CON-20261209-13] |
| Uploads | PDF, Markdown, text; 25 MB; the system suggests which document an upload belongs to and the uploader confirms. | [CON-20261209-7], [CON-20261209-5] |
| Deletion | A written reason is required. The CTO approves every deletion. | [CON-20261209-20], [CON-20261209-21] |
| Cost guard | Per-person daily limits on uploads and lookups. | [CON-20261209-19] |
| Scale | About 15 developers, 10 projects, 500 documents per project. A lookup returns in under 3 seconds. | [CON-20261209-14] |
| Consistency | When in doubt, consistency over availability. Reads that decide access or approval go to the primary database, never a replica or a cache. If an answer cannot be confirmed, the app refuses and says so. | [CON-20261209-28] |
| Invisible AI | Machine work runs in the backend as queue jobs behind one provider-neutral port and is never presented as AI on screen. Citations, evidence labels and "Suggested" stay visible. A person confirms suggestions; machine work never approves. No model call on the lookup path except the query embedding. | [CON-20261209-29] |
| Client data | Synthetic data only until the client confirms in writing (CL-1). | [CON-20261209-4] |

## 3. Target topology

```mermaid
flowchart TB
    dev["Developer (browser)"]
    agent["Coding agent (MCP client)"]
    google["Google Workspace (OIDC)"]
    subgraph railway["Railway"]
        web["Next.js app"]
        api["ContextFlow service (Python)"]
        pg[("PostgreSQL + pgvector")]
        bucket[("Private bucket (S3 API)")]
    end
    openai["OpenAI (embeddings)"]
    together["Together AI (agents)"]
    dev --> web
    web -->|sign-in| google
    web -->|session| api
    agent -->|agent token| api
    api --> pg
    api --> bucket
    api -->|"synthetic data until CL-1"| openai
    api -->|"synthetic data until CL-1"| together
```

[proposed] The browser never talks to the database or the bucket. Every read and write goes through the service, which checks project membership on each call. [ADR]

The MCP transport is [open]. Today's server is a local process started for each request (`backend/mcp_server/server.py`, spawned from the Next.js routes) [code]. That is not a remote service. Module P9 begins with a short spike to prove that Codex and Claude Code can call a remote MCP service with a bearer token. No unauthenticated MCP endpoint is ever exposed. [ADR]

## 4. Modules

One sentence per module, and none uses "and". The order and the numbers are the plan's [plan]; the sentences are reworded on 2026-12-10 so that the rule holds.

| Module | Responsibility | Owns (proposed tables) |
|---|---|---|
| P0 Architecture | Holds the approved target design. | none |
| P1 Identity | Gives every request a verified person. | accounts, sessions |
| P2 Access | Decides what an actor may reach. | org_roles, projects, project_memberships, agent_tokens |
| P3 Persistence | Gives every module a portable PostgreSQL interface. | migrations only |
| P4 Search | Finds project-scoped passages by meaning. | embeddings |
| P5 Storage | Keeps source files in a private, immutable object store. | object_refs |
| P6 Documents | Tracks each document through its versions. | documents, document_versions, deletion_requests |
| P7 Decisions | Governs the life of a decision. | decisions, conflicts |
| P8 Context | Builds the current, cited context for a task. | context_packages |
| P9 Agent | Gives coding agents an authenticated way to ask for context. | acknowledgments |
| P10 Operations | Makes the Railway deployment recoverable. | none |
| P11 Validation | Proves the full journey end to end. | test fixtures only |

Audit events belong to a shared audit service called by every module, not to one module. [proposed] Each module owns its tables. No other module reads them directly. Modules never import each other. [Five Module Rules in `CLAUDE.md`]

`backend/mcp_server` stays the entry layer of the backend and is not a module. It may call the modules directly. [DECISIONS.md, 2026-12-07]

The HTTP API layer is also an entry layer. It reads from one module and passes plain data to the next, holds no business logic and sits outside the modules, so Context can use approved decisions and passages without any module calling another. [DECISIONS.md, 2026-12-10; CON-20261209-26] Its folder is fixed in CF-INF-03.

## 5. Boundaries that are never relaxed

From ADR-001 section 5 and the answers.

- Identity: validate issuer, audience, signature, expiry, state, nonce and PKCE, and the hosted-domain claim. A Workspace identity alone grants nothing; the account must be approved. No public signup.
- Authorization: the database's active memberships are the authority. Project membership is checked at every page, API, MCP, job, query, vector and object boundary. A project id sent by a client is never proof of access.
- Database: the runtime role is not the table owner and cannot bypass row security. Isolation is proven with tests against a real, isolated PostgreSQL.
- Storage: private bucket, immutable keys, checksum check, short-lived signed URLs. The existence of a file in another project is never revealed, so same-checksum files are deduplicated only inside one project.
- Audit: append-only. The audit record is written in the same transaction as the action. No tokens, secrets or document content in logs.
- Agents: no secret ever reaches a browser or an agent. A token cannot exceed its owner's access.
- Cost: exact-checksum dedupe before any paid call, batched embeddings, bounded and idempotent jobs, hard spend alerts. [ADR]

## 6. Today's prototype and the gap

Read from the repo [code], from the audit of 2026-12-07 (`docs/codebase-audit.md`):

- The browser and the Next.js routes call Supabase directly (CON-188). The service-role key is used in the web app (CON-184). RLS policies are hard-wired to one UUID (CON-183). Every request acts as one fixed user (CON-182).
- Upload and analyze routes do not validate file type, size or content (CON-185). The routes start a Python process for every request (CON-186).
- Five migrations exist and have no rollbacks. They are grandfathered. New migrations need a tested rollback. [DECISIONS.md]

Migration work is design only until approved: inventory every Supabase call, freeze the contracts, build SQL and S3 adapters, prove them on a local Postgres and a fake S3, then rehearse an export and import on synthetic data. A cutover needs the live-data inventory first; the Supabase project must never be assumed empty. [ADR section 6 and plan section F]

## 7. Where this differs from ADR-001

| Subject | ADR-001 and the plan | Now |
|---|---|---|
| Agent identity | A separate principal with scoped grants, no impersonation | A token is its own identity, owned by one developer, never exceeding that developer's access. [CON-20261209-22] |
| Agent credential | Open | A personal token, 30 days, revocable, ended when the CTO disables the person. [CON-20261209-3], [CON-20261209-18] |
| Roles | Owner, Admin, Member; project roles Project Admin, Developer, Reviewer | Owner, Admin, Member. The project-role list is [open]. [CON-20261209-23] |
| Notification | Not specified | In-app inbox and agent checkpoints only. [CON-20261209-6] |
| Date | Estimates 15 to 22 engineer-days for the Railway move and sign-in alone | Full V1, target about June 2027. [CON-20261209-25] Replaces 1 Jan and 15 Jan 2027. See section 9. |
| Git base | "Main versus any staging convention" deferred | `dev`, then `staging`, then `main`. [DECISIONS.md, 2026-12-07] |
| Playbook | Version deferred | The current template playbook is the authority. [CON-20261209-12] |

When PR #3 merges, ADR-001 should get a short note pointing to this section.

## 8. Open

- Exact capabilities of each project role (Project Admin, Developer, Reviewer) and who may delegate. [ADR section 6], [plan section I]
- Which maintained OIDC and session library to use, the session lifetime, and the remote MCP transport.
- Which pgvector image on Railway (a high-availability cluster needs Railway's official Postgres image, which ships pgvector), who patches it, who owns backups, and whether replication can be synchronous. The recovery targets were set on 2026-12-10 and replace the ADR's unapproved proposal. [CON-20261209-28]
- Whether the existing Supabase project holds data that must be kept.
- Retention and deletion periods, and the compliance owner.
- The Railway plan and credits, the region, and the monthly budget with alert thresholds.
- Hosted domain and the first Owner's sign-in (emergency account recovery too).
- CL-1: client permission to process OMNIX data and to send it to the model providers.

## 9. Schedule evidence

ADR-001 estimates 15 to 22 engineer-days one time for Railway plus direct Google sign-in, excluding approvals and live-data migration. The scoping in `docs/features.md` (2026-12-10) sizes the full V1 at 126.5 engineer-days, 61 features, plus or minus 30%. There are 17 weekdays to 1 Jan 2027 and 27 to 15 Jan. The 15 Jan buffer will not hold for full V1. On 2026-12-10 the CTO kept the full scope and moved the target to about June 2027 (planning figure 7 June 2027, not a commitment date; CON-20261209-25, DECISIONS.md 2026-12-10). The milestones are in section 6 of `docs/features.md`.
