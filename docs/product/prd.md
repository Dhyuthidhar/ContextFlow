# PRD: ContextFlow V1

Status: draft, 2026-12-09. Built from the V1 product spec (`CONTEXTFLOW_V1_PRODUCT_AND_IMPLEMENTATION_SPEC.md`) and the CTO's answers on the page "Requirement answers: ContextFlow" (IDs CON-20261209-1 to -14). Nothing here is invented. Where neither source answers, the item is marked **open**.

Source tags: [spec] = the V1 spec. [CON-20261209-n] = a recorded CTO answer. [open] = not decided. [needs to be seen] = cannot be settled in words.

## 1. Purpose

ContextFlow is an internal tool for company developers. It keeps approved product requirements apart from implementation evidence, and gives coding agents current, authorized context before they change code. [spec §1]

Before an agent changes affected code, a developer must be able to:
- get the latest approved requirement, with its source and version
- see a conflicting proposal
- ask for a human decision
- keep the result with a full history

The first validation case is OMNIX cancellation of a work order that has reserved or consumed materials. [spec §5]

## 2. Problem

Context is scattered across requirements, notes, discussions, code and agent sessions. An agent can use an old document, miss an earlier decision, treat a guess as verified, or invent behaviour when the documents say nothing. [spec §1]

## 3. Users and roles

| Who | What they can do | Source |
|---|---|---|
| CTO (organization admin) | The only person who approves a change to an approved requirement. Reassigns document owners. | [CON-20261209-9], [CON-20261209-8] |
| Developer | Works in the projects they are a member of. Uploads documents, proposes decisions and revisions. | [CON-20261209-9] |
| Project reviewer (a member with this role) | Resolves conflicts and flags issues. Cannot approve a change to an approved requirement. | [CON-20261209-9] |
| Document owner | A field on each document, not a role. May submit a new draft version. | [CON-20261209-9], [spec CF-05] |
| Coding agent | No role of its own. Acts as the developer whose personal token it uses and reads only what that developer can read. | [CON-20261209-3], [CON-20261209-9] |

Sign-in is Google Workspace, company accounts only (@surviant.in). [CON-20261209-2]

## 4. Scope

**In V1:** every module of the plan, Gate 0 and P0 to P11. [CON-20261209-1]

**Out of V1** [spec §2]: enterprise billing, public signup, a full pull-request guardian, autonomous code editing, live production ingestion, automatic client sign-off, universal notifications, universal source-control integration. Also out: DOCX files [CON-20261209-7], email and chat notifications [CON-20261209-6], and a read-only role [CON-20261209-9].

**Open:** whether anything in the spec's out-of-scope list should come back before 15 Jan. Not asked, the spec list stands.

## 5. Requirements

CF-01 to CF-15 are the requirements of the spec, section 3. Priorities and statuses are as in the spec. The table adds what the CTO's answers decide.

| ID | Requirement (short) | Decided by the answers |
|---|---|---|
| CF-01 | Projects, users, roles, membership. Server-side access checks on every read, write and agent tool. | Roles and sign-in as in section 3. Access is enforced in the server, not in database policies. [CON-20261209-9], [CON-20261209-10] |
| CF-02 | Upload PDF, Markdown, text, with source metadata. | PDF, Markdown, text only, 25 MB maximum per file. Anything else is rejected with a clear message. [CON-20261209-7] |
| CF-03 | Find exact duplicates and likely revisions. Never merge or overwrite silently. | Exact duplicate by checksum. For any other file the system suggests matches and the uploader confirms. Name or text similarity alone never decides. [CON-20261209-5] |
| CF-04 | Stable document identity, immutable versions. | No further decision. |
| CF-05 | Owner may submit a draft. A non-owner revision needs CTO authorization. | Documents of a departed owner follow the non-owner rule until the CTO reassigns them. [CON-20261209-8] |
| CF-06 | A change to an approved business rule needs CTO approval. | The same. Reviewers cannot approve it. [CON-20261209-9] |
| CF-07 | Record proposed, approved, rejected, superseded decisions. | Each decision carries a client sign-off field: not required, required, obtained. A developer must attach an email when marking it obtained. The CTO needs a short note and may attach an email. The CTO's approval makes the decision current either way. ContextFlow never contacts the client. [CON-20261209-11] |
| CF-08 | Retrieve approved current context with citations. | No further decision. |
| CF-09 | Show conflicts. A human resolves material ambiguity. | A reviewer or the CTO resolves it, as in section 3. |
| CF-10 | Agent-facing MCP integration. | Authenticated by a personal token per developer. Tokens expire and can be revoked. [CON-20261209-3] |
| CF-11 | Pre-edit and pre-PR freshness checks. | Agents find a change when they call these checks. No live push. [CON-20261209-6] |
| CF-12 | Notify affected developers and record acknowledgments. | In-app inbox and banner only. [CON-20261209-6] |
| CF-13 | Audit trail of access, revisions, approvals, retrievals, acknowledgments. | A rejected action is also recorded. [CON-20261209-13] |
| CF-14 | Index engineering lessons by failure pattern. | No further decision. |
| CF-15 | Supersede without erasing. | No further decision. |

## 6. Flows

The three flows are in the spec, section 4: ingestion and versioning, intent resolution and approval, and agent handoff and freshness. The answers change these steps:

- **Upload:** validate type and size first. Check the checksum. If it is not an exact duplicate, show suggested matches and let the uploader choose a document or "new document". [CON-20261209-5], [CON-20261209-7]
- **Approval:** if two people act on the same proposal at the same time, the first is recorded. The second is rejected with a message that shows what the first person did and the current state. No locks. [CON-20261209-13]
- **Concurrent upload of two revisions:** same rule. The second becomes a rejected attempt in the audit trail. [CON-20261209-13]
- **Change notice:** an inbox entry the developer acknowledges, and a flag the agent sees at its next checkpoint. [CON-20261209-6]

[needs to be seen] the upload screen with the suggestion list, and the inbox. A screen sketch is needed before P6 and P8.

## 7. Limits and performance

About 15 developers, 10 projects, 500 documents per project. A context lookup returns in under 3 seconds. A 25 MB upload is processed within a few minutes. One Railway app and one database; no scaling work in V1. [CON-20261209-14]

## 8. Security and client data

From the spec, section 7, and the answers:
- Access is enforced on the server for every API, agent tool, vector search and storage path. Client-side filtering is never an access control. [spec §7]
- Service-role credentials are never exposed to browsers or agents. [spec §7]
- Real OMNIX content is not ingested until the client confirms in writing that storing, indexing and sending text to OpenAI and Together AI is allowed. Until then only synthetic data is used. [CON-20261209-4] Client question CL-1.
- Agent tokens expire and can be revoked. Every action is recorded against a person. [CON-20261209-3]
- Model output is untrusted. It may propose a change but cannot authorize one. [spec §7]
- No compliance claim is made. [spec §7]

**Open:** token lifetime; retention and deletion rules for documents and the audit trail; how the audit trail is made tamper-resistant. The spec asks for these to be defined with the compliance owner.

## 9. Platform

Railway runs the app, PostgreSQL with pgvector, and S3-compatible object storage. Supabase is not used. The five existing migrations and the storage code are reworked. [CON-20261209-10]

## 10. Delivery

Target 1 Jan 2027, buffer to 15 Jan 2027. [CON-20261209-1], [CON-20261206-1] Modules: Gate 0, P0 Architecture, P1 Identity, P2 Access, P3 Persistence, P4 Search, P5 Storage, P6 Documents, P7 Decisions, P8 Context, P9 Agent, P10 Operations, P11 Validation (Jira epics CON-4 to CON-16).

**Schedule risk, for the CTO's attention:** the scope is the full plan, with a move off Supabase, in about three weeks for one person. The 15 Jan buffer may not hold. This is a recorded decision, not an error.

## 11. Definition of done

The spec's release gate, section 9, applies in full. In addition:
- The upload rules of section 6 have automated tests, including the rejection cases.
- The collision rule has a test for a double approval and for two simultaneous revisions.
- Cross-project reads fail for sign-in sessions and for agent tokens.

## 12. Open items

| Item | Status |
|---|---|
| Real OMNIX schema and role permissions | Open. Blocked by CL-1. The OMNIX team (STAX) is the source. |
| Token lifetime and the revoke screen | Open |
| Retention, deletion and audit tamper resistance | Open, needs the compliance owner |
| Screens for upload suggestions and the inbox | Needs to be seen |
| Order of work inside the 3 weeks | Open, for planning after requirement review |

## 13. Questions for the client

| ID | Question | Why it matters | Status |
|---|---|---|---|
| CL-1 | Does the OMNIX agreement allow storing and indexing OMNIX documents, and sending their text to OpenAI (embeddings) and Together AI (agents)? | Real OMNIX documents cannot be ingested until confirmed in writing. It blocks the authorized OMNIX run in P11. | Open: ask client through the PM |

## 14. Next

Requirement review of this page, then scoping by the PQR method. Nothing in a Jira epic changes until the review is read by the CTO.
