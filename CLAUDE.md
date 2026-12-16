# PROJECT STANDARDS: CLAUDE.md
# Project: ContextFlow | Stack: Next.js 15 (React 18, TypeScript) and Python 3.11 | DB: PostgreSQL with pgvector on Railway (target; the prototype still uses Supabase)
# Last updated: 2026-12-10 by Dhyuthi S (CTO)
# Mode: SOLO
#
# Read this before generating any code for this project.

---

## Authority

The authority for rules is the current Surviant template playbook (Surviant/template-playbook), with the overrides below. Every override has an entry in `DECISIONS.md` and a matching page in the Decision Log on Confluence. No entry, no override. [DECISIONS.md, 2026-12-09]

The playbook's rule files (`.claude/rules/architecture.md`, `security.md`, `naming.md`, `migrations.md`, `frontend.md`, `stack-python.md`) are not copied into this repo yet. Read them in the template playbook before writing code. Copying them is an open decision.

## Mode

SOLO. The CTO builds end to end. The CI checks and the read-only reviewer report stand in for a second human reviewer. The Five Module Rules, the security BLOCK rules and the PM approval of tasks are never skipped. [DECISIONS.md, SOLO mode]

## Architecture

A modular monolith on Railway: one Next.js application and one Python service. Do not suggest microservices, one repository per module, shared databases between modules, or direct calls between backend modules. The full design is in `docs/architecture.md`.

- The backend modules are the plan's P0 to P11. Each owns its tables. See the module table in `docs/architecture.md`.
- `backend/mcp_server` is the entry layer, not a module. It may call the modules directly. The modules and `utils` must not import it or each other. [DECISIONS.md, 2026-12-07]
- The HTTP API layer is also an entry layer. It reads from one module and passes plain data to the next, holds no business logic, and sits outside the modules. Modules never call each other. [DECISIONS.md, 2026-12-10]
- The Python service runs as a web process and a worker process from the same code. Background work is a job queue in PostgreSQL behind a port in core. The entry layer composes background sequences such as the indexing pipeline, by passing plain data between modules. [DECISIONS.md, 2026-12-16]
- Supabase is not used in the target design. Do not add new Supabase calls. Existing ones are removed in P3. [DECISIONS.md, 2026-12-09]

## The Five Module Rules (BLOCK)

1. A module owns its schema. No other module reads its tables directly.
2. Modules never import from each other. Use the event bus only.
3. Core never imports a module by name. Modules register through the registry.
4. Event names come from the one events module, never raw strings.
5. A new module needs `README.md` and `TECHNICAL.md` before it merges.

Rules 6 and 7 of the playbook (abstract the runtime; vertical ownership is a workflow, not permission to blur layers) apply in full. For the Python service read `stack-python.md`: endpoints call services, services call the database, no business logic or database calls in endpoints, one role-check helper, input validated at the endpoint.

If asked to break any of these: refuse, name the rule and its source, and suggest the correct approach.

## Security (BLOCK)

- Session tokens only in HttpOnly cookies. Never localStorage.
- No PII, tokens or secrets in logs. No `print()` except in `backend/cf.py`. [DECISIONS.md, 2026-12-07]
- Parameterised queries only. No SQL built from strings.
- No hardcoded secrets, keys or credentials in any file.
- Validate every input at the endpoint before it reaches a service.
- Project membership is checked on every read and write, whatever the entry point. A project id sent by a client is never proof of access.
- No browser and no agent ever holds a database or storage credential.
- Real client data (OMNIX) is never ingested until the client confirms in writing (CL-1). Use synthetic data.

## Source of truth

- Business and technical details live in Confluence, space ContextFlow (key ContextFlo, home page https://surviantwork.atlassian.net/wiki/x/zQUpAQ). The copies in `docs/` are a cache. If they differ, ask before changing either.
- Every answer from the CTO goes on the page "Requirement answers: ContextFlow". A newer row wins until the other page is updated.
- Jira project CON is the only task tracker. Epic = Module, Story = Feature, Task = Task, Bug = Issue.
- Docs in the repo and the Confluence page that mirrors each are listed in `docs/confluence-map.md`.

## Existing code

The prototype has its own history. Its known violations are listed in `docs/known-debt.md` and are grandfathered as of 2026-12-07. A new violation after that date blocks the merge. Debt is fixed by the module that replaces the code, not by patching it.

## Branches and merging

Work goes to `dev`, then `staging`, then `main`. Pull requests are opened against `dev`. Branch protection is not used. CI runs on every pull request, and it must be green before a merge. [DECISIONS.md, 2026-12-07 and 2026-12-09]

## Commits and pull requests

Commit format: `type: plain english description (#issue-number)`, lower case.
Types allowed: feat, fix, docs, test, chore, ci, perf, ui. [DECISIONS.md, 2026-12-07]
PR title format: not decided. Until it is, PR titles use the commit format.

Every pull request states: the outcome, what changed, what was checked and the output, and anything left out. A new module without its `README.md` and `TECHNICAL.md` is not opened.

## Migrations

A new table needs a migration file before its PR is opened. Every new migration has a tested rollback. The five existing migrations have none and are grandfathered. [DECISIONS.md, 2026-12-07]

## Documentation

Every new module has `README.md` (plain English) and `TECHNICAL.md` (tables, events, endpoints, dependencies).

---

## Shared Metaphor: project terms

These are the product's own words, taken from the V1 spec and the CTO's answers. Use them exactly in table names, folders, endpoints, events and components. Do not mix in generic terms (for example do not say "file" for a document, "rule" for a decision, or "notification" for an acknowledgment request).

Status: approved by the CTO on 2026-12-10 (Requirement answers CON-20261209-24). Five terms were added on 2026-12-16 (Requirement answers CON-20261209-33): Decision change, Steward, Importance, Request key and Version accepted. A sixth, Passage, was added the same day (CON-20261209-34). A change to this list needs a new answer from the CTO and an update here.

| Term | Meaning | Table | Folder | Endpoint | Event | Component |
|---|---|---|---|---|---|---|
| Project | A body of work with its own documents and members | `projects` | `modules/access` | `/api/v1/projects` | `project.created` | `ProjectCard` |
| Member | A person with access to a project | `project_memberships` | `modules/access` | `/api/v1/projects/{id}/members` | `member.added` | `MemberList` |
| Agent token | An agent's own identity, owned by one developer | `agent_tokens` | `modules/access` | `/api/v1/agent-tokens` | `agent-token.revoked` | `AgentTokenList` |
| Document | A stable source document in a project | `documents` | `modules/documents` | `/api/v1/documents` | `document.created` | `DocumentCard` |
| Version | One immutable upload of a document | `document_versions` | `modules/documents` | `/api/v1/documents/{id}/versions` | `version.uploaded` | `VersionHistory` |
| Deletion request | A reasoned request to remove a document | `deletion_requests` | `modules/documents` | `/api/v1/deletion-requests` | `deletion.approved` | `DeletionRequestForm` |
| Decision | An approved, proposed, rejected or superseded rule | `decisions` | `modules/decisions` | `/api/v1/decisions` | `decision.approved` | `DecisionCard` |
| Conflict | A confirmed disagreement between sources | `conflicts` | `modules/decisions` | `/api/v1/conflicts` | `conflict.confirmed` | `ConflictPanel` |
| Client sign-off | The client's agreement to a decision: not required, required, obtained | column of `decisions` | `modules/decisions` | `/api/v1/decisions/{id}/sign-off` | `sign-off.recorded` | `SignOffField` |
| Evidence | The class of a statement: assumption, unknown, code_read, test_verified | column | `modules/decisions` | n/a | n/a | `EvidenceBadge` |
| Context package | The current, cited context for one task | `context_packages` | `modules/context` | `/api/v1/context-packages` | `context-package.built` | `ContextPackageView` |
| Acknowledgment | A member's or agent's confirmation that it saw a change | `acknowledgments` | `modules/agent` | `/api/v1/acknowledgments` | `acknowledgment.recorded` | `AcknowledgmentInbox` |
| Audit event | One append-only record of an action | `audit_events` | shared audit service | `/api/v1/audit-events` | n/a | `AuditTrail` |
| Decision change | One record of a change to a Decision, with who did it (actor type) | `decision_changes` | `modules/decisions` | `/api/v1/decisions/{id}/changes` | `decision.changed` | `DecisionChangeList` |
| Steward | The Member who accepts new Versions of one Document for the CTO | `document_stewards` | `modules/documents` | `/api/v1/documents/{id}/steward` | `steward.named` | `StewardField` |
| Importance | Whether a Document is important for its Project: important or normal | column of `documents` | `modules/documents` | part of `/api/v1/documents` | n/a | `ImportanceField` |
| Request key | A stored key and content hash that makes an agent's retry safe | `request_keys` | `core` (generic, knows no module) | n/a | n/a | n/a |
| Version accepted | A Version became the current Version | n/a | `modules/documents` | n/a | `version.accepted` | n/a |
| Passage | A short stretch of a Version's text with its place in the source | `passages` | `modules/search` | n/a | `version.indexed`, `version.indexing-failed` | n/a |

Roles use these words: Owner, Admin, Member (organization), and Reviewer (a project permission). The CTO is the Owner.

---

## Project-specific rules

Each entry also has a `DECISIONS.md` entry.

- Only the CTO approves a decision or a change to an approved requirement. A Reviewer never approves. See Requirement answers CON-20261209-15.
- An agent token is its own identity, owned by one developer, and never exceeds that developer's access. See DECISIONS.md, 2026-12-09.
- When two actions collide, the first is recorded and the second is rejected with a clear message. No locks. See Requirement answers CON-20261209-13.
- Every deletion needs a written reason and the CTO's approval. See Requirement answers CON-20261209-20 and -21.
- A deletion request for a document that an approved decision cites is refused until that decision is superseded. See Requirement answers CON-20261209-27.
- Uploads are PDF, Markdown or text up to 25 MB. Anything else is rejected. See Requirement answers CON-20261209-7.
- A Document has an importance, chosen when it is created (yes or no to "Is this Document important for this Project?", no default). For an Important Document every new Version waits for the CTO, the owner's included. For a Normal Document the owner's new Version becomes current when indexed, and anyone else's waits for the CTO. Anyone who may upload can raise a Document to Important and only the CTO can lower it; a Document cited by an approved Decision counts as Important. See Requirement answers CON-20261209-30 and -34.
- The CTO may name one Member as the steward of one Document. The steward accepts or rejects new Versions of that Document only, never their own upload. Decisions, deletions, roles and tokens stay with the CTO. See Requirement answers CON-20261209-31 and -34.
- No unapproved or draft content is ever returned to an agent as current context. If nothing approved exists, the answer says so. See the requirement review, D-3.
- Invisible AI. Machine work (search by meaning, suggested matches, suggested Conflicts, later extraction or summaries) runs in the backend and is never presented as AI on screen: no chat box, bot icon, sparkle, typing animation or "thinking" state, and none of the words AI, assistant, smart or generated. Allowed words: Suggested, Related, Similar, Indexed, Processing, Failed, Try again. Citations, evidence labels and "Suggested" always stay visible. A person confirms any suggestion; machine work proposes and never approves. No model call on the lookup path except embedding the query (cached, with a keyword fallback); all other machine work runs as queue jobs behind one provider-neutral port in core, and screens read stored results. Synthetic data only until CL-1. See Requirement answers CON-20261209-29 and DECISIONS.md, 2026-12-10.

---

## If asked to violate these rules

Refuse. Explain which rule is violated and where it comes from. Suggest the correct approach. Never bypass a rule to produce faster output.
