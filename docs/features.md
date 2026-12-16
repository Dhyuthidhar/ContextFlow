# Features: ContextFlow V1 (PQR scoping)

Status: draft for CTO review, 2026-12-10. On 2026-12-10 the CTO chose option A (section 6) and answered O-1 and O-9 (section 7). **Do not create tasks from this document until the CTO has read the Out of Scope lists and the remaining open items in section 7.** Nothing here authorizes provisioning, migration, deployment or live data (ADR-001 section 8).

Built from: `docs/architecture.md`, `CLAUDE.md` (Shared Metaphor, approved 2026-12-10, CON-20261209-24), `docs/product/prd.md`, `docs/product/requirement-review.md`, the V1 spec (CF-01 to CF-15), the implementation plan (branch `codex/contextflow-v1-architecture-docs`, PR #3), the CTO's answers CON-20261209-1 to -24, and the Jira import (epics CON-4 to CON-16, 55 stories).

How to read it:
- **P** is what the system does, in product words. **Q** is how it is built. **R** is why it exists. **Done** is a list of pass or fail checks.
- Feature IDs `CF-XXX-nn` are the plan's. A feature marked **(new)** is not in the Jira import yet and has no Jira key. It was added because a CTO answer needs it. The keys are not invented here.
- Terms are the approved Shared Metaphor: Project, Member, Agent token, Document, Version, Deletion request, Decision, Conflict, Client sign-off, Evidence, Context package, Acknowledgment, Audit event. Names marked † are new event names or endpoints. They are not in the approved table. They are listed in section 8 and must be registered in the events module before use (Five Module Rules, rule 4).
- Folders are written `modules/<name>` as in the approved table. They sit under `backend/` in the Python service. The parent folder is proposed, see O-7.
- Effort is in engineer-days for one developer working with an AI coding agent. It includes tests, the module's `README.md` and `TECHNICAL.md`, and the fixes after CI. It does not include waiting for approvals, provisioning on Railway, or any live data move.

## 1. Summary

| Module | Responsibility (one sentence) | Features | Days |
|---|---|---|---|
| Gate 0 (baseline, not a module) | Closes the prototype baseline before new work. | 3 | 1.5 |
| P0 Architecture | Holds the approved target design. | 3 | 8.5 |
| P1 Identity | Gives every request a verified person. | 2 | 7.5 |
| P2 Access | Decides what an actor may reach. | 7 | 14.5 |
| P3 Persistence | Gives every module a portable PostgreSQL interface. | 4 | 14 |
| P4 Search | Finds project-scoped passages by meaning. | 4 | 11 |
| P5 Storage | Keeps source documents in a private, immutable object store. | 4 | 7 |
| P6 Documents | Tracks each document through its versions. | 10 | 23.5 |
| P7 Decisions | Governs the life of a decision. | 8 | 16.5 |
| P8 Context | Builds the current, cited context for a task. | 5 | 7.5 |
| P9 Agent | Gives coding agents an authenticated way to ask for context. | 6 | 14.5 |
| P10 Operations | Makes the Railway deployment recoverable. | 4 | 7 |
| P11 Validation | Proves the full journey end to end. | 5 | 8.5 |
| **Total** | | **65** | **141.5** |

Confidence is about plus or minus 30%, so 99 to 184 days. Section 6 sets this against the date.

**Changed 2026-12-16** (CON-20261209-34): the total moved from 126.5 to 141.5 days and the feature count from 61 to 65, by accepting the integration plan (`docs/integration-plan.md`, +10.5 days) and the three CTO-asked additions CF-DOC-09 (3 days), CF-DOC-10 (1 day) and the importance rule inside CF-DOC-05 (0.5 day). The days are my estimates, plus or minus 30%, and are planning figures, not commitments.

## 2. Gate 0: close the baseline

Gate 0 is not a module. It is the plan's list of things that must be true before P1 starts.

### CF-BASE-01 Confirm the PR #1 baseline is trustworthy (0.5 d)
- **P:** The team knows the prototype's tests, typecheck and advisories are honest, so later failures mean new problems.
- **Q:** PR #1 is merged (2026-11-06). Record in `docs/codebase-audit.md` what CI runs today: the Python 3.11 suite (14 tests), frontend lint, typecheck, build, dependency audit and the secret scan. Record the open advisories (five moderate, in the eslint 8 dev chain, left unforced).
- **R:** A new module cannot be judged against a baseline nobody has read.
- **Done:** (1) the three CI jobs pass on `dev`; (2) the advisory list is in the audit file with a decision on each; (3) CON-189 stays Done.

### CF-BASE-02 Review and merge the PR #2 design system onto `dev` (1 d)
- **P:** The agreed design system (screens, components, keyboard and accessibility tests) is in the codebase.
- **Q:** PR #2 is open against `main` and PR #3 is stacked on it. Retarget both to `dev` (project rule: work goes dev, staging, main), recheck the real diff, run lint, typecheck, build and the Playwright design-system tests, then merge. Needs the CTO's go-ahead for the retarget.
- **R:** Every screen in P1 to P9 uses these components. Building screens first on another base would be rebuilt.
- **Done:** (1) PR #2 and PR #3 base is `dev`; (2) all CI jobs green; (3) the design-system Playwright test passes; (4) nothing is merged into `main`.

### CF-BASE-03 Choose the controlling playbook and the Git branch flow (0 d, already decided)
- **P:** One rulebook and one branch flow.
- **Q:** Decided: the current template playbook (CON-20261209-12, Decision Log 2026-12-09) and dev, staging, main (Decision Log 2026-12-07). Nothing to build. The story can be closed with a link to both entries.
- **R:** Removes an open decision from the plan.
- **Done:** the Jira story is closed with the two links.

**Out of scope for Gate 0:** fixing the prototype's debt (it is fixed by the module that replaces the code); merging anything into `staging` or `main`.

## 3. P0 Architecture

Responsibility: holds the approved target design. P0 is documents plus the shared core, not business behaviour.

### CF-INF-01 Record ADR-001 and the plan through the documentation PR (0.5 d)
- **P:** The design decision and the plan are in the repository's history on the right branch.
- **Q:** Retarget PR #3 to `dev`, merge it, and add a one-paragraph note to ADR-001 pointing to `docs/architecture.md` section 7 (where the answers differ). No code.
- **R:** The ADR is the authority the architecture cites. It must exist on `dev`.
- **Done:** (1) ADR-001 and the plan exist on `dev`; (2) the note links the differences; (3) Confluence map updated.

### CF-INF-02 Current-to-target adapter map, costs, risks, data classification (1.5 d)
- **P:** A map from every place today's code touches Supabase, storage or auth to its replacement, with the cost and risk of each.
- **Q:** Read-only. Cite file and line for each call. Verify from the vendor's public documentation that Railway offers PostgreSQL with pgvector and S3-compatible buckets (assumption S3 in the review) and which image. Add data classes (synthetic, client-owned, internal). No Railway account call.
- **R:** P3, P4 and P5 depend on these assumptions. A wrong one costs days later.
- **Done:** (1) the map lists every `.from`, `.rpc` and storage call; (2) each assumption is tagged verified or unverified with its source; (3) the CTO has read it.

### CF-INF-03 Core skeleton: registry, event bus, events module, shared helpers, job queue (6.5 d) **(new)**
- **P:** The shell every module plugs into, so modules never import each other.
- **Q:** `backend/core/`: the module registry (modules register themselves, core never imports one by name), an in-process event bus for publish and subscribe, the entry layer that composes reads across modules (decision O-1; this feature fixes the folder of its HTTP part and keeps it free of business logic), one events module holding every event name, a provider-neutral port for machine work (embed, classify, extract, summarise) with a fake for tests, so no module or endpoint knows a provider (Invisible AI, CON-20261209-29; its effort is not yet sized and is not in the 3 days), shared config injection, the shared logger with masking, `deps.py` with the single role-check helper and the project-membership check, and the request-id middleware. **Added 2026-12-16 (integration plan, CON-20261209-34):** the job queue as a port in core with a PostgreSQL adapter (jobs table owned by core; one atomic claim statement with a lease; retries with jitter; a parked poison job; a dedupe key; priority lanes; queue metrics from day one), the worker as a second process of the same Python service (needs its DECISIONS entry), the fan-out for one upload into several jobs, and a small spike that compares our own thin adapter with wrapping an existing library (D1), decided inside this feature and kept behind the port either way. Includes a test that fails if a module imports another module.
- **R:** The Five Module Rules cannot be kept without it, and no rule check exists today.
- **Done:** (1) a sample module registers with no change to core; (2) an import of one module by another fails the test; (3) a raw event string fails lint; (4) logs mask tokens.

**Out of scope for P0:** a second ADR; infrastructure provisioning; code migration.

## 4. P1 Identity

Responsibility: gives every request a verified person. Owns `accounts`, `sessions`. Folder `modules/identity` (proposed).

### CF-AUTH-01 Google Workspace sign-in and secure sessions (5 d)
- **P:** A developer clicks sign in, uses their company Google account, and lands in ContextFlow. Other accounts are refused.
- **Q:** A maintained OIDC and session library (choice open, O-3). Validate issuer, audience, signature, expiry, state, nonce and PKCE. Check the signed hosted-domain claim equals `surviant.in`. Key identity on the stable `sub`. HttpOnly, Secure, SameSite session cookie, never `localStorage`. Logout, idle and absolute expiry, CSRF protection, session fixation test. No secret reaches the browser bundle or logs. Endpoints `/api/v1/auth/*`†.
- **R:** Today every request acts as one fixed user (CON-182). Nothing else can be trusted until this is fixed.
- **Done:** (1) tampered or expired token is rejected; (2) hosted-domain mismatch is rejected; (3) a correct email on a wrong domain is rejected; (4) logout ends the session; (5) CSRF negative test passes; (6) no cookie readable from script; (7) callbacks tested against a fake identity provider, no live Google call in tests.

### CF-AUTH-02 Account states and the controlled Owner bootstrap (2.5 d)
- **P:** A new person signs in once and waits as "pending". A disabled person is refused even with an open session. The first Owner is created in a controlled way.
- **Q:** `accounts.state` pending, active, disabled. A pending account has no Member rows and sees only a waiting screen. The first Owner is created by a one-time, audited command run by the CTO, never by a public path. The state check runs on every request, so disabling applies at the next call. Account recovery for the Owner is a documented manual step (open, O-5).
- **R:** The CTO disables a person here when they leave (CON-20261209-18), because ContextFlow does not watch Google.
- **Done:** (1) unknown person ends pending; (2) pending person reads nothing; (3) a disabled person with a live session gets 403 on the next call; (4) the bootstrap command works once and writes an Audit event; (5) no account is deleted automatically.

**Out of scope for P1:** public signup, passwords, other identity providers, watching Google for deactivated accounts, single sign-out from Google, multi-factor beyond what Google enforces.

## 5. Modules P2 to P11

### P2 Access
Responsibility: decides what an actor may reach. Owns `org_roles`, `projects`, `project_memberships`, `agent_tokens`. Folder `modules/access`.

#### CF-IAM-01 Organization roles Owner, Admin and Member (1.5 d)
- **P:** Every account has one of three roles. The CTO is the Owner.
- **Q:** `org_roles` table, one row per account, a migration with rollback. The role-check helper (`require_role`) in `core` reads it through Access. Role names live in one constants module, never inline.
- **R:** Account approval and project creation depend on knowing who is Owner.
- **Done:** (1) a Member calling an Owner-only endpoint gets 403; (2) role names appear in code only in the constants module; (3) a migration rollback test passes.

#### CF-IAM-02 Employee account approval by Owner or Admin (1.5 d)
- **P:** The Owner or an Admin sees pending people and approves or rejects them.
- **Q:** An approvals screen and `/api/v1/accounts`†. The entry layer checks the role through Access, then asks Identity to change the account state (Access never writes Identity's table). Approval gives no Project membership. Writes an Audit event.
- **R:** No public signup (ADR-001): a company Google account alone grants nothing.
- **Done:** (1) a Member cannot approve; (2) an approved account has no Project; (3) a rejected account stays pending or is refused as designed and is recorded; (4) two simultaneous approvals: the first is recorded, the second is told what the first did (CON-20261209-13).

#### CF-IAM-03 Admin promotion and demotion: Admin proposes, Owner approves (1.5 d)
- **P:** An Admin can ask to make someone an Admin or to remove it. Only the Owner decides.
- **Q:** A role-change request record, a screen for the Owner, no self-approval, Audit events for allowed and denied. Owner transfer is a separate protected action, not built here.
- **R:** ADR-001 requires it and the CTO chose that role model (CON-20261209-23). Candidate to defer, see section 6.
- **Done:** (1) an Admin cannot promote directly; (2) the Owner approves and the role changes at the next request; (3) denied attempts are in the audit list.

#### CF-IAM-04 Projects, Members and project roles, deny by default (3 d)
- **P:** The CTO creates a Project and adds or removes Members. A Member may hold the Reviewer permission. Nothing is visible without membership.
- **Q:** `projects`, `project_memberships` with permission flags (Reviewer; the other project roles are open, O-3). The CTO alone creates a Project (derived default D-8). A "client-owned" flag on the Project refuses uploads until an authorization note is recorded (D-9). `/api/v1/projects`, `/api/v1/projects/{id}/members`. Events `project.created`, `member.added`. Membership is read at each call.
- **R:** Every other module's isolation rests on this table.
- **Done:** (1) a person with no membership gets 403 with no metadata; (2) a project id sent by the client is not proof (substitution test); (3) removing a Member takes effect at the next call; (4) a client-owned Project refuses an upload with a clear message.

#### CF-IAM-05 Agent tokens: own identity, 30 days, revocable (2.5 d)
- **P:** A developer creates a token for their agent, sees it once, can revoke it, and it stops working after 30 days.
- **Q:** `agent_tokens` stores only a hash, owner, name, created, expiry, revoked. The token reaches only the owner's Projects and never more than the owner can reach. Disabling the owner ends their tokens. `/api/v1/agent-tokens`. Events `agent-token.revoked`, `agent-token.created`†. Audit events record the token and its owner.
- **R:** Answers CON-20261209-3, -18 and -22. Without it the agent has no safe way in.
- **Done:** (1) the token value is shown once and never logged; (2) an expired token returns 401; (3) a revoked token fails the next call; (4) a disabled owner's token fails; (5) the token cannot read a Project its owner cannot; (6) the audit entry names both.

#### CF-IAM-06 Enforce authorization on every access path (3 d)
- **P:** No path reaches another Project's data: pages, API, agent tool, command line, SQL, vector search, storage, background jobs.
- **Q:** A cross-project test harness with two Projects, two people and two Agent tokens, run against every path. `401` for unauthenticated and `403` for forbidden. A shared contract test each module must pass. The Next.js server routes call the Python service only (no direct database).
- **R:** Release gate of the spec (section 9): cross-project access controls have automated tests.
- **Done:** (1) the harness covers each listed path; (2) Project B's data is never returned to a Project A Member or token; (3) no response reveals that data exists elsewhere; (4) revocation applies at the next call.

#### CF-IAM-07 Per-person daily limits on uploads and lookups (1.5 d) **(new)**
- **P:** Each developer and each Agent token has a daily limit. Over it, the call is refused with a clear message. The CTO can raise it.
- **Q:** A usage counter per person and per token per day, checked before any paid provider call. Numbers set from configuration. `/api/v1/limits`†. The limit message names the limit and the reset time.
- **R:** A runaway agent or a large upload can run up the provider bill (CON-20261209-19).
- **Done:** (1) the call after the limit is refused with 429 and a message; (2) the provider is not called when refused; (3) the CTO raising the limit takes effect at once; (4) the counter resets daily.

**Out of scope for P2:** a read-only role, groups or teams, role delegation by Members, Owner transfer, single-sign-on group sync, per-document permissions.

### P3 Persistence
Responsibility: gives every module a portable PostgreSQL interface. Folder `modules/persistence` (proposed). Owns migrations only.

#### CF-DATA-01 Inventory current Supabase use and freeze contracts (2 d)
- **P:** A complete list of what the prototype reads and writes, with the outputs frozen as test fixtures.
- **Q:** Every browser and backend `.from`, `.rpc` and storage call, with fixtures of the current query and upload results on synthetic data. No live credential used.
- **R:** Without frozen contracts a port cannot be proved equal.
- **Done:** (1) the inventory matches a grep of the code; (2) each call has a fixture; (3) no live credential is used.

#### CF-DATA-02 Parameterized SQL repositories replace Supabase calls (7 d)
- **P:** The app behaves the same, but no code calls Supabase.
- **Q:** Each module owns its repository functions with `$1`, `$2` placeholders. The browser's direct database access becomes server endpoints that check membership. Vector similarity is rewritten without `auth.uid()` (with CF-SEARCH-02). Existing upload, query and command-line behaviour kept. **Added 2026-12-16:** connect through the cluster's proxy, never to one node; on a dropped connection reconnect and retry only operations that are safe to repeat (reads, and writes that carry an idempotency key); connection caps per process; same region and private network as the app.
- **R:** Removes CON-188, CON-183 and CON-184 at the source.
- **Done:** (1) no `supabase` import remains in the app; (2) no string-built SQL (a lint check); (3) every fixture from CF-DATA-01 passes; (4) the browser calls no database.

#### CF-DATA-03 Cross-project isolation on a real isolated PostgreSQL (3 d)
- **P:** The database itself refuses to cross a Project boundary.
- **Q:** A non-owner runtime role that cannot bypass row security; row-level policies or an equivalent verified on a throwaway PostgreSQL started for tests; transaction-local actor context, reset when the connection returns to the pool.
- **R:** Defence in depth for the highest-risk bug class.
- **Done:** (1) a two-Project SQL test returns zero foreign rows; (2) a pooled connection never carries the last actor; (3) a role bypass attempt is refused.

#### CF-DATA-04 Migration runner with tested rollbacks (2 d) **(new)**
- **P:** Every new table has an up and a down migration that has been run.
- **Q:** A small runner that applies, rolls back and re-applies each migration on the test database; a check that every new migration file has a rollback. The five old migrations are grandfathered (Decision Log 2026-12-07).
- **R:** The playbook requires a tested rollback for every new migration.
- **Done:** (1) up, down and up again passes for every new migration; (2) a migration without a rollback fails the check; (3) the old five are skipped by name.

**Out of scope for P3:** moving real data, a production cutover, a second database, an ORM.

### P4 Search
Responsibility: finds project-scoped passages by meaning. Owns `embeddings`. Folder `modules/search` (proposed).

#### CF-SEARCH-01 Verify the pgvector image and a disposable local target (1.5 d)
- **P:** A local database like the Railway one, to build and test against.
- **Q:** Check the vendor documentation for the pgvector image, run a matching container locally, document the version and who patches it.
- **R:** Review assumption S3 is unverified.
- **Done:** (1) the container starts with the extension; (2) the image and version are written down; (3) tests run against it in CI.

#### CF-SEARCH-02 Vector similarity without Supabase `auth.uid()` (4 d)
- **P:** Search returns passages by meaning, only from the caller's Projects.
- **Q:** The similarity query takes the Project IDs as parameters from the server, never from the client; an index; embeddings batched by size, with the model version stored. No unscoped fallback. **Added 2026-12-16:** a measurement on synthetic data at about 125,000 vectors per Project (500 Documents times about 250 passages) decides between one `passages` table filtered by Project and one partition per Project (D6); `hnsw.iterative_scan` is set explicitly; if exact search is fast enough at this size, no index is built.
- **R:** Replaces a function that depends on Supabase auth.
- **Done:** (1) ranking matches the frozen fixtures; (2) a query without a Project scope returns nothing; (3) a two-Project test returns no foreign passage.

#### CF-SEARCH-03 Cited retrieval with source and Version references (2.5 d)
- **P:** Every passage shows which Document, Version and place it came from.
- **Q:** Each embedding row points to a Version and a location; superseded Versions are excluded from "current" queries; results carry the citation.
- **R:** Spec release gate: every indexed assertion links to a Version and location.
- **Done:** (1) every returned passage has a Version and location; (2) a replaced Version does not appear in current results; (3) the citation stays the same on repeat.

#### CF-SEARCH-04 Extractor and chunker: passages with stable ids (3 d) **(new, accepted 2026-12-16)**
- **P:** An uploaded Document is split into passages that keep their place in the source, so a citation always points to a Version and a location.
- **Q:** In `modules/search` (the extractor counts as part of making passages; D14). Paragraph-first rule: split at paragraphs, merge a paragraph under about 40 words with its neighbour, split one over about 300 words at sentence ends. Each passage has a stable id (the same bytes give the same ids), a sentence range, a `chunker_version` and the `embedding_model`. Scanned or empty PDFs are detected and end as failed with a reason, with no text recognition (D7). The extractor keeps blank lines that separate paragraphs (the prototype removes them). Passage text is stored encrypted per Project key in PostgreSQL (D4, option B), passed as plain data through the entry layer, never by a module import. New term `passages` (CON-20261209-34).
- **R:** Citations by Version and location need passages that do not move when a Document is read again, and the flow of upload to indexed needs one rule for splitting.
- **Done:** (1) the same file gives the same passage ids twice; (2) a passage under about 40 words is merged and one over about 300 is split; (3) a scanned PDF fails with a reason; (4) a passage has a Version and a sentence range; (5) stored passage text is not readable in a database dump; (6) a retry does not duplicate passages.
- **Left out:** text recognition for scans, hybrid keyword search (D11), re-ranking.

**Out of scope for P4:** other models, hybrid keyword search, re-ranking models, cross-project search.

### P5 Storage
Responsibility: keeps source documents in a private, immutable object store. Owns `object_refs`. Folder `modules/storage` (proposed).

#### CF-STOR-01 Private S3-compatible storage adapter (2 d)
- **P:** Uploaded documents are kept in a private store.
- **Q:** A provider interface with an S3 implementation and a fake for tests (provider pattern, no SDK in services). Config injected. No bucket is public.
- **R:** Today's storage is tied to Supabase.
- **Done:** (1) the same tests pass on the fake and the S3 implementation; (2) no SDK import outside the provider; (3) a public read attempt fails.

#### CF-STOR-02 Immutable checksum and Version object naming (1 d)
- **P:** A stored object is never overwritten.
- **Q:** Key from project, Version id and SHA-256; a second write to the same key is refused; the checksum is checked after write.
- **R:** Immutable Versions (CF-04).
- **Done:** (1) an overwrite is refused; (2) a corrupted write is detected; (3) same bytes in two Projects give two separate objects.

#### CF-STOR-03 Authorized reads with short-lived signed URLs (1.5 d)
- **P:** A Member can download a source document, nobody else can.
- **Q:** The server checks membership, then issues a URL valid for minutes. The bucket name or the existence of another Project's object never appears in a response.
- **R:** Storage must not become a leak.
- **Done:** (1) a non-Member gets 403 with no hint; (2) an expired URL fails; (3) logs hold no signed URL.

#### CF-STOR-04 Encryption and compression with key versions (2.5 d) **(new, accepted 2026-12-16)**
- **P:** Stored documents are encrypted and compressed before they reach the bucket, so a leak of the bucket alone reveals nothing readable.
- **Q:** A cipher and a compressor behind small interfaces. Compress first (zstd), then encrypt (AES-GCM, random nonce, authenticated data = Project id, Version id, key version). PDFs are not compressed again. A data key per Project, wrapped by a master key, with the key version stored beside each object so keys can be rotated. The master key is a service variable, never in a file or a log, and is backed up outside Railway before the first real upload (D13; the owner of that backup is not yet named). Uploads are read as a stream with a hard stop at 25 MB, then encrypted in one pass (D3); the number of uploads handled at the same time is capped (start with 4). Libraries `cryptography` and `zstandard` pass the licence check (D8). The cipher is also used by CF-SEARCH-04 for passage text.
- **R:** The CTO asked that documents be encrypted and compressed before they enter storage.
- **Done:** (1) a stored object is not readable without the key; (2) a changed byte fails authentication; (3) a key version is stored and an object written under an old version still reads; (4) a file over 25 MB is stopped while streaming; (5) the master key is in no file, log or database dump.
- **Left out:** automatic key rotation, a hardware key service, any vault product (licences).

**Out of scope for P5:** public links, a content delivery network, large-file resumable upload, virus scanning (open, see O-8).

### P6 Documents
Responsibility: tracks each document through its versions. Owns `documents`, `document_versions`, `deletion_requests`. Folder `modules/documents`.

#### CF-DOC-01 Stable Document id and immutable Version ids (2 d)
- **P:** A Document keeps one identity while its Versions change.
- **Q:** `documents` (id, project, owner, classification, importance, current approved Version), `document_versions` (id, ordinal, checksum, object ref, uploader, status, replaces). Bytes never change. Events `document.created`, `version.uploaded`. `/api/v1/documents`, `/api/v1/documents/{id}/versions`.
- **R:** CF-04 and CF-15: history must be reconstructable.
- **Done:** (1) a new Version never edits an old one; (2) the ordinal is gapless per Document; (3) history lists all Versions with uploader and time.

#### CF-DOC-02 Exact duplicate detection by SHA-256 inside the Project (1.5 d)
- **P:** Uploading the same bytes twice gives the first Document back, with no second index.
- **Q:** Unique constraint on Project and checksum, so two simultaneous uploads give one winner and the loser gets the existing Document. No lookup across Projects. No embedding call on a duplicate.
- **R:** Cost and clarity; D-12, review C2.
- **Done:** (1) the second upload creates no Version and no embedding; (2) simultaneous uploads produce one record; (3) the same file in Project B is stored again and not revealed.

#### CF-DOC-03 Suggested matches, uploader confirms (2.5 d)
- **P:** After an upload that is not an exact duplicate, the screen shows likely matching Documents. The uploader picks one or "new Document".
- **Q:** Suggestions from name and passage similarity, shown in an upload screen (needs a sketch before building, "needs to be seen" in the PRD). The server never links by itself (CON-20261209-5). The choice is stored and audited.
- **R:** Name or text similarity must not decide identity (CF-03).
- **Done:** (1) a similar but different file is never auto-linked; (2) choosing "new Document" creates a new Document; (3) the choice is in the audit list.

#### CF-DOC-04 Revision creates a draft Version with a diff and history (3 d)
- **P:** A changed upload becomes a draft Version beside the current one, with a diff.
- **Q:** Text diff of extracted text; the draft is not indexed as current; `VersionHistory` screen. Rejected drafts are kept with the reason (D-4).
- **R:** CF-04 and CF-05.
- **Done:** (1) the prior approved Version stays current; (2) the diff is shown; (3) a rejected draft stays in history with its reason.

#### CF-DOC-05 Owner revision, non-owner proposed revision, owner reassignment (3 d)
- **P:** Whether a new Version goes live by itself or waits for the CTO depends on whether the Document is Important for its Project (the CTO's answer of 2026-12-15, CON-20261209-30). The CTO can reassign an owner.
- **Q:** Rules enforced in the service. **Importance, decided by the CTO:** when a Document is created the uploader must answer "Is this Document important for this Project?", yes or no, with no default. It is stored as `importance` on `documents` (important or normal; a new column name, to be registered). **Important:** every new Version, whoever uploads it (the owner too), is a draft until the CTO accepts it. **Normal:** the owner's new Version becomes current when it is indexed, and the Audit event says "accepted by rule: Normal Document, owner". Anyone else's new Version of a Normal Document still waits for the CTO, or for the Document's steward if the CTO has named one (CF-DOC-10). A departed owner's Documents follow the non-owner rule until the CTO reassigns (CON-20261209-8). Reassignment writes an Audit event. A first-wins check for two revisions at once (CON-20261209-13). Restore (CF-DOC-09) follows the same rule as an upload by that person. **Safeguards, accepted 2026-12-16 (CON-20261209-34; the CTO asked me to go ahead and change them in V2 if needed):** (a) anyone who may upload can raise a Document to Important, only the CTO can lower it, each change an Audit event; (b) a Document cited by an approved Decision counts as Important and cannot be lowered while it is cited, so a wrong "No" at creation cannot bypass review; (c) the CTO's accept screen lists the approved Decisions and proposals that cite the Version being replaced. Effort: 0.5 d more than before (2.5 d to 3 d), my estimate, now in the 141.5-day total.
- **R:** CF-05 and the answers on ownership.
- **Done:** (1) a Document cannot be created without an answer to the importance question; (2) any new Version of an Important Document waits for the CTO, including the owner's; (3) the owner's new Version of a Normal Document becomes current when indexed and the Audit event says so; (4) a non-owner's new Version of a Normal Document waits for the CTO; (5) the CTO accepts or rejects; (6) reassignment is audited; (7) the second of two simultaneous revisions is rejected with a message and recorded; (8) anyone who may upload can raise a Document to Important and only the CTO can lower it, each change audited; (9) a Document cited by an approved Decision cannot be lowered; (10) the accept screen lists the Decisions that cite the Version being replaced.

#### CF-DOC-06 Indexing status, retry and idempotency (2.5 d)
- **P:** Each Version shows whether it is uploading, processing, indexed, rejected or failed, and why.
- **Q:** Text extraction and chunking are now CF-SEARCH-04; the retries, leases and orphan handling now come from the job queue (CF-INF-03), so this feature is smaller (4 d to 2.5 d, 2026-12-16). It keeps the status of each Version, batched embeddings, bounded concurrency, retry with a limit (3 tries, then Failed with a manual "Try again"), and a clean-up job for orphans when the object or the row write fails (C5). A scanned or empty PDF ends as failed with a reason, never silently missing. Events `version.indexed`† and `version.indexing-failed`†.
- **R:** Review E3, E4, D-2.
- **Done:** (1) a zero-text PDF is failed with a reason; (2) a provider outage leaves the Version processing and it retries; (3) a retry does not duplicate chunks or paid calls; (4) an orphan object is removed.

#### CF-DOC-07 Deletion request with a written reason and CTO approval (3.5 d) **(new)**
- **P:** A developer asks to delete a Document they uploaded, giving a reason. The CTO approves or rejects. The CTO's own deletion also needs a reason.
- **Q:** `deletion_requests` (document, requester, reason, state, decided by, decided at). Only the CTO deletes core Documents uploaded by the CTO. While pending, the Document stays visible and agents keep using it. Approval removes the Document, its Versions, objects and passages permanently, and writes an Audit event that has the reason, who, when and what, with no content. Events `deletion.requested`†, `deletion.approved`. **Added 2026-12-16 (D10, option A):** if a Version is still being indexed when its Document is deleted, the indexing job is cancelled and cleaned up, and a tombstone stops a late job from saving passages for a deleted Version. `/api/v1/deletion-requests`. If an approved Decision cites the Document, the request is refused with a message naming those Decisions until they are superseded (answer O-9, CON-20261209-27). Proposed and rejected Decisions do not block. After deletion, a superseded Decision that cited it keeps its statement, reason and dates and shows that its source was removed, with the date and the deletion request id.
- **R:** CON-20261209-20 and -21.
- **Done:** (1) a request without a reason is refused; (2) a developer cannot request deletion of a CTO-uploaded Document; (3) a pending request changes nothing; (4) approval removes the object, passages and rows and the audit record has no content; (5) the second of two simultaneous decisions is rejected with a message; (6) a request for a Document cited by an approved Decision is refused and names the Decision; (7) after deletion the superseded Decision still reads and shows its source as removed.

#### CF-DOC-08 Upload validation: type, size, clear rejection (1.5 d) **(new)**
- **P:** Only PDF, Markdown and text up to 25 MB are accepted. Anything else is refused at once with a plain message.
- **Q:** Checked at the endpoint before the service: extension, content sniffing, size limit, streaming so a large body is not read first. Replaces the prototype's unchecked route (CON-185). Rejected attempts are recorded.
- **R:** CON-20261209-7, CON-185, and the security rule on input validation.
- **Done:** (1) a 26 MB upload is refused; (2) a renamed executable is refused; (3) a DOCX is refused with a message; (4) a rejected attempt is in the audit list.

#### CF-DOC-09 Travel through Versions, name a Version, restore as a new Version (3 d) **(accepted 2026-12-16)**
- **Status:** asked for by the CTO on 2026-12-11 ("travel through each version, like GitHub"). My estimate, plus or minus 30%. **In the 141.5-day total since 2026-12-16** (CON-20261209-34).
- **P:** A Member can open any Version of a Document, step to the previous or next, compare any two, see which Version was current on a date, give a Version a short name, and restore an old Version as a new one. History is never rewound or edited.
- **Q:** Open a Version: read the stored bytes through Storage, show the extracted text read-only with page numbers (the text is already produced for indexing; no second extractor). Stable address per Version (`/api/v1/documents/{id}/versions/{version_id}`; `GET .../text` is proposed). Compare any two: the text difference is computed on demand from the two texts, never stored; paragraph level using the passage rule; a time and size limit, past which the screen says to download both. "As of" a date: the Version with the latest acceptance time on or before that date, from `document_versions` only (acceptance time is stored when a Version becomes current). Name: one short label (60 characters) per Version, changeable by the owner and the CTO, each change an Audit event; the Version bytes never change. Restore: creates a new draft Version that points to the same stored object (no copy), with `restored_from` set, ordinal +1, and the normal approval rule for new Versions. The duplicate-checksum rule applies to uploads only, so a restored Version is not refused as a duplicate. The restored Version reuses the passages and vectors already made for identical bytes (stable passage ids, same passage rule and model) and does not pay for them again. Restoring the Version that is already current is refused with a clear message. Reads are the same project-membership checks as any Version.
- **R:** Versions matter most for important files. Seeing and comparing the whole history, and recovering from a bad Version without losing anything, is what makes the immutable history useful.
- **Done:** (1) every Version opens read-only and the previous and next steps visit each one; (2) any two Versions compare, and an oversized difference says so; (3) "as of" returns the Version that was current on that date, or says none was; (4) a label change is audited and the Version bytes are unchanged; (5) a restored Version is a new numbered draft marked "restored from", needs the same approval as any new Version, and is not refused as a duplicate; (6) restoring the current Version is refused; (7) a non-Member gets 403 with no hint.
- **Left out:** per-person colored edits, live co-editing, a Project-wide "as of" view (it would combine this with CF-DEC-04's state at a time; open), a "Suggested" one-line summary of what changed (a later candidate under Invisible AI).

#### CF-DOC-10 Document steward: the CTO hands the acceptance of Versions of one Document to one person (1 d) **(accepted 2026-12-16)**
- **Status:** chosen by the CTO on 2026-12-15 as option A of the delegation question ("A"). The effort is my estimate, plus or minus 30%. **In the 141.5-day total since 2026-12-16.** Options B (a per-Project approver who can also approve Decisions) and C (a temporary deputy for a date range) were not chosen for now.
- **P:** The CTO can name one Member of the Project as the steward of one Document. The steward accepts or rejects new Versions of that Document, which otherwise wait for the CTO. The CTO can name, change or remove a steward at any time. A steward cannot approve a Decision, approve a deletion, change a role or a token, or change who is steward. Those stay with the CTO (CON-20261209-15, -20, -21, -23).
- **Q:** A table `document_stewards` in P6 (Document id, steward Member id, named by, named at, removed at), one active row per Document, with a migration and a tested rollback. The accept action in CF-DOC-05 asks the Documents service whether the caller is the CTO or the active steward of that Document; the Project membership check still applies (CF-ACC). Every naming, change and removal, and every accept or reject by a steward, is an Audit event that records "accepted by [name], steward, for the CTO". Stewardship is read from the primary database (CON-20261209-28). The permission is kept as a general "can accept Versions of this Document" check, so that a wider delegation (B or C) can be added later by a new CTO answer without changing this table. **Safeguards, accepted 2026-12-16 (CON-20261209-34):** (a) a steward cannot accept a Version they uploaded themselves; (b) a steward who leaves the Project, or is disabled, loses the role at once and the Versions waiting go back to the CTO; (c) a Version waiting for a steward shows "Waiting for [name], steward" and the CTO can still accept it.
- **R:** Versions of important files need a trusted person to accept them, and one CTO cannot be that person for every file as the team grows. A named steward spreads that work without giving away Decisions.
- **Done:** (0) a steward cannot accept their own upload, and a steward who leaves the Project or is disabled loses the role at once; (1) the CTO names a steward and the steward's accept moves a waiting Version to Current; (2) a steward who tries to approve a Decision or a deletion gets a refusal that names the CTO-only rule; (3) removing the steward sends waiting Versions back to the CTO; (4) every action is in the Audit trail with the steward's name and the words "steward, for the CTO"; (5) a non-Member cannot be named (403, no hint); (6) the migration has a tested rollback.
- **Left out:** more than one steward per Document, a Project-wide approver, approval of Decisions by anyone but the CTO, a temporary deputy.

**Out of scope for P6:** DOCX, an editor inside ContextFlow, merging Documents, cross-Project deduplication, OCR for scanned PDFs, automatic owner transfer, virus scanning, undelete.

### P7 Decisions
Responsibility: governs the life of a decision. Owns `decisions`, `conflicts`. Folder `modules/decisions`. The Audit event features below are built here but live in the shared audit service (`audit_events`), called by every module.

#### CF-DEC-01 Decision states (2 d)
- **P:** A Decision is proposed, approved, rejected or superseded, with the source Version it rests on.
- **Q:** `decisions` (project, scope as free text, statement, state, author, source Version ids, evidence class). `/api/v1/decisions`. Event `decision.proposed`†.
- **R:** CF-07.
- **Done:** (1) only the four states exist; (2) a Decision without a source Version is refused; (3) a rejected Decision is kept with its reason.

#### CF-DEC-02 CTO-only approval with reasoning, bound to the source Version (2.5 d)
- **P:** Only the CTO approves. The approval records the reason and the time.
- **Q:** Approval carries the Version it was based on and fails if that moved (E6, C1). First wins on a collision (CON-20261209-13). A Reviewer or a document owner cannot approve. Event `decision.approved`.
- **R:** CF-06, CON-20261209-15.
- **Done:** (1) a Reviewer gets 403; (2) approval without a reason is refused; (3) an approval on a replaced source Version is rejected; (4) double approval: the second is told what the first did.

#### CF-DEC-03 Conflict suggested by the system, confirmed by a person (3.5 d)
- **P:** The system shows passages that look like they disagree with an approved Decision. A Reviewer or the CTO confirms or dismisses each.
- **Q:** `conflicts`; suggestions from similarity search (P4 results passed in by the entry layer, decision O-1); nothing blocks an agent until a person confirms; the proposer cannot resolve their own Conflict except the CTO (D-11). `ConflictPanel`. Events `conflict.suggested`†, `conflict.confirmed`.
- **R:** CF-09, CON-20261209-17.
- **Done:** (1) a suggestion alone blocks nothing; (2) a confirmed Conflict is shown to agents; (3) a proposer cannot resolve their own; (4) a dismissal is recorded with a reason.

#### CF-DEC-04 Supersession lineage and history reconstruction (2 d)
- **P:** An approved Decision that replaces another keeps the old one visible as historical.
- **Q:** A replaces link, a "state at time T" query, no erasure. Event `decision.superseded`†.
- **R:** CF-15.
- **Done:** (1) history at an earlier date returns the Decision current then; (2) a superseded Decision is not current; (3) nothing is deleted.

#### CF-DEC-05 Client sign-off tracked apart from approval (1.5 d)
- **P:** Each Decision shows "not required", "required" or "obtained" for the client.
- **Q:** A column of `decisions`. Marking obtained: a developer must attach an email; the CTO needs a short note and the email is optional (CON-20261209-11). Approval is independent. ContextFlow never contacts the client. `SignOffField`. Event `sign-off.recorded`.
- **R:** Agents must see a Decision still waiting on the client.
- **Done:** (1) a developer cannot mark obtained without an email; (2) the CTO can with a note; (3) approval works with sign-off "required"; (4) agents see the state.

#### CF-AUD-01 Append-only Audit events written in the same transaction (2.5 d)
- **P:** Important actions leave a permanent record that cannot be edited.
- **Q:** `audit_events` in the shared audit service; insert-only for the runtime role; written in the action's transaction (C6); the list in D-10 (upload, Version, Decision change, approval, rejection, Conflict action, Acknowledgment, token create or revoke, deletion, role change, each context retrieval without content). `/api/v1/audit-events`, `AuditTrail`.
- **R:** CF-13.
- **Done:** (1) an action with a failed audit write rolls back; (2) an update or delete of an audit row is refused; (3) each D-10 action has a row.

#### CF-AUD-02 Audit access and role changes, allowed and denied (1.5 d)
- **P:** A refused action is also recorded.
- **Q:** Denied authorization attempts and role transitions write Audit events with the actor, target and reason. Only the Owner and Admin read the full list.
- **R:** CON-20261209-13 and ADR-001.
- **Done:** (1) a denied attempt appears; (2) a Member cannot read the full list; (3) role changes show before and after.

#### CF-AUD-03 Redacted logs (1 d)
- **P:** Logs hold no secret, token, personal data or document content.
- **Q:** The shared logger masks known patterns; a test greps captured logs for token and content markers; no `print()` outside `backend/cf.py`.
- **R:** Security rule, BLOCK.
- **Done:** (1) a test with a fake token finds it absent from logs; (2) document text is never logged; (3) the print check passes.

**Out of scope for P7:** automatic approval, more than one approver, a deputy for the CTO (accepted risk E9), automatic conflicts that block agents, contacting the client, editing an approved Decision in place.

### P8 Context
Responsibility: builds the current, cited context for a task. Owns `context_packages`. Folder `modules/context`.

#### CF-CTX-01 Separate Evidence classes (1.5 d)
- **P:** Every statement shows whether it is an assumption, an unknown, code-read or test-verified.
- **Q:** An Evidence column set by the uploader or proposer; "test-verified" needs a link or pasted run output (D-7), nothing is checked automatically. `EvidenceBadge`.
- **R:** An agent must not treat inference as verification (CF-08).
- **Done:** (1) each class is returned separately; (2) test-verified without a link is refused; (3) approved and unapproved are never mixed.

#### CF-CTX-02 Immutable citations and a context digest (2 d)
- **P:** A Context package lists its sources by Version and location and carries a digest.
- **Q:** Built in one consistent snapshot (C4). Digest of Decision ids and Version ids. Event `context-package.built`. `/api/v1/context-packages`, `ContextPackageView`.
- **R:** Freshness checks compare digests.
- **Done:** (1) the same inputs give the same digest; (2) a citation never changes after approval of a later Version; (3) a build during an approval shows either old or new, never a mix.

#### CF-CTX-03 Superseded content is excluded from current context (1 d)
- **P:** Old Versions and old Decisions never appear as current.
- **Q:** Filters in the entry layer's reads and in the package build.
- **R:** CF-15.
- **Done:** (1) a superseded Decision is absent; (2) a replaced Version's passages are absent; (3) history still returns them.

#### CF-CTX-04 A conflicting proposal never outranks an approved Decision (1.5 d)
- **P:** If nothing approved exists the answer says so. Drafts are never returned as current.
- **Q:** Explicit "no approved context found" answer (D-3); pending proposals shown in a separate section labelled pending.
- **R:** Project rule on unapproved content.
- **Done:** (1) a draft is never in the current section; (2) the empty case returns the explicit answer; (3) a confirmed Conflict is flagged beside the Decision.

#### CF-CTX-05 Cross-project exclusion in context retrieval (1.5 d)
- **P:** A Context package contains only the caller's Projects.
- **Q:** Project scope from the server, never the client; passed to Search and Decisions by the entry layer.
- **R:** Spec: never return a cross-project snippet.
- **Done:** (1) a two-Project test returns zero foreign items; (2) a forged Project id is refused; (3) an agent token cannot reach beyond its owner.

**Out of scope for P8:** automatic summarising of the whole Project, a general chat answer, ranking models, caching across Projects.

### P9 Agent
Responsibility: gives coding agents an authenticated way to ask for context. Owns `acknowledgments`. Folder `modules/agent`. `backend/mcp_server` stays the entry layer.

#### CF-AGT-01 Authenticated MCP or service transport (4 d)
- **P:** Codex or Claude Code connects to ContextFlow with a token.
- **Q:** First a two-day spike to prove a remote MCP client can call the service with a bearer token (S2). If it cannot, a plain HTTPS endpoint with a small client. Token checked on every call (CF-IAM-05). No unauthenticated endpoint. The per-request local process is retired.
- **R:** The prototype's MCP server is a local process per request. It is not a service.
- **Done:** (1) a client with a valid token calls a tool; (2) no token gets 401; (3) a revoked token fails the next call; (4) the spike result is written down.

#### CF-AGT-02 `get_context`: a task-scoped Context package (2.5 d)
- **P:** The agent asks for context for its task and gets approved Decisions, sources, assumptions and the digest.
- **Q:** The request names a Project and one or more Decision ids or a task label (derived default D-6, to be confirmed, O-4). Each call is checked, written to the audit list without content, and counted against the daily limit.
- **R:** CF-10.
- **Done:** (1) the response has citations and a digest; (2) an unknown Project is refused; (3) the call is in the audit list; (4) over the limit is refused.

#### CF-AGT-03 `inspect_changes`: pre-edit and pre-PR freshness check (2.5 d)
- **P:** Before it edits or opens a PR the agent asks whether its context is still current.
- **Q:** Compares the digest with the latest. A change is relevant when the old Version or Decision is in the agent's last package (D-5). Relevant: the answer says to pause and shows the diff. Irrelevant: it only informs. Every agent in the Project is flagged at its next check (CON-20261209-16). No push.
- **R:** CF-11.
- **Done:** (1) a relevant change returns "pause" with a diff; (2) an irrelevant change does not block; (3) an agent that never fetched the Decision is still flagged.

#### CF-AGT-04 `propose_decision` with an idempotency key (1.5 d)
- **P:** An agent can propose a Decision. It cannot approve one.
- **Q:** Creates a proposed Decision. Same key and payload returns the first result; same key with another payload is refused (C3). Model output is untrusted.
- **R:** Spec section 7: AI may propose, never authorize.
- **Done:** (1) a retry creates one proposal; (2) a conflicting payload is refused; (3) the proposal is never current context.

#### CF-AGT-05 `acknowledge_update` and persisted Acknowledgments (1.5 d)
- **P:** An agent or a person confirms they saw a change, and the confirmation is kept.
- **Q:** `acknowledgments` (recipient, change, time). `/api/v1/acknowledgments`. Event `acknowledgment.recorded`. A developer's own Acknowledgment is the required one. Idempotent.
- **R:** CF-12.
- **Done:** (1) a repeat does not duplicate; (2) the Acknowledgment is in the audit list; (3) an agent's Acknowledgment does not satisfy the developer's.

#### CF-AGT-06 In-app Acknowledgment inbox and banner (2.5 d) **(new)**
- **P:** A Member sees changed Decisions in an inbox and a banner and acknowledges them. No email and no chat.
- **Q:** `AcknowledgmentInbox` and a banner, listing the changes that affect the Member's Projects. Needs a sketch before building ("needs to be seen").
- **R:** CON-20261209-6 and -16.
- **Done:** (1) every Member of the Project gets an entry for an approved change; (2) acknowledging clears it; (3) a non-Member sees nothing.

**Out of scope for P9:** push or always-on agent notification, email or chat, an agent approving anything, autonomous code editing, a full PR guardian, source-control integration.

### P10 Operations
Responsibility: makes the Railway deployment recoverable. No business tables. Drafts only. **Provisioning, live credentials, copying data, deployment and merge each need your separate approval.**

#### CF-OPS-01 Railway service topology as an infrastructure-as-code draft (2 d)
- **P:** A written, reviewable description of the Railway services.
- **Q:** App, service, database, bucket, private networking, sizing from the measured memory of today's app. A draft file, not applied.
- **R:** ADR-001 section 8.
- **Done:** (1) the draft validates offline; (2) no live call was made; (3) the CTO has read it.

#### CF-OPS-02 Health and readiness probes and a non-secret config sample (1 d)
- **P:** Railway can tell if the service is alive and ready.
- **Q:** `/health` and `/ready` (database and bucket reachable); a sample config with no secret.
- **R:** Needed for safe deploys.
- **Done:** (1) ready fails if the database is down; (2) the sample has no secret (secret scan passes).

#### CF-OPS-03 Environment separation and secrets handling (1.5 d)
- **P:** Development, staging and production never share credentials.
- **Q:** Per-environment variable lists; no secret in the repository; the browser and agents hold no database or storage credential.
- **R:** Security rule, BLOCK.
- **Done:** (1) the secret scan passes; (2) a doc lists each variable and where it lives; (3) no credential is in the browser bundle.

#### CF-OPS-04 Backups, point-in-time recovery, restore rehearsal and cost alerts (2.5 d)
- **P:** A tested way back from a bad day, and a warning before a bill grows.
- **Q:** Backup plan and the recovery targets the CTO set on 2026-12-10 (CON-20261209-28, O-5): high-availability cluster with point-in-time recovery, connection through the cluster's single entry point, reconnect with growing waits, and a primary-only read rule (Decision Log 2026-12-10); a restore rehearsal on a throwaway database; spend alert thresholds for the CTO to approve.
- **R:** Release gate: real restore evidence before launch.
- **Done:** (1) a restore on the test database matches row and object counts and checksums; (2) the cluster cost is checked and approved by the CTO; (3) the alert thresholds are written.

**Out of scope for P10:** applying anything to Railway, multi-region, autoscaling, a separate worker unless measured necessary, uptime monitoring services.

### P11 Validation
Responsibility: proves the full journey end to end. Test fixtures only. **Synthetic data only until CL-1 is answered in writing.**

#### CF-OMX-01 Synthetic OMNIX fixtures (2 d)
- **P:** Realistic made-up OMNIX documents and a made-up audit for the cancellation case.
- **Q:** Fixtures from the spec's candidate rules (section 5.1), labelled as candidates, not facts or client-approved. Separate evidence classes.
- **R:** Lets the whole flow run with no client data.
- **Done:** (1) each fixture is marked synthetic; (2) the candidate rules are marked as candidates; (3) no real OMNIX text is present.

#### CF-OMX-02 Ingest sources as separate Evidence classes (1.5 d)
- **P:** The requirement source and the read-only audit are ingested separately, each cited by Version.
- **Q:** Upload via the real path; real OMNIX waits for CL-1 and the OMNIX team's schema.
- **R:** Spec experiment criterion 1.
- **Done:** (1) both are separate Documents; (2) each retrieval cites an exact Version; (3) a repeated upload creates one Document.

#### CF-OMX-03 Demonstrate the cancellation Conflict (1.5 d)
- **P:** The candidate rule and the audit's observation show as a possible Conflict.
- **Q:** The static analysis is shown as code-read Evidence, not executed proof.
- **R:** Spec criterion 4.
- **Done:** (1) the Conflict is suggested and a Reviewer confirms it; (2) it is labelled code-read; (3) it does not replace an approved Decision.

#### CF-OMX-04 Approval, stale agent context and Acknowledgment walkthrough (2 d)
- **P:** One recorded run: propose, approve, an agent finds its context stale, acknowledges.
- **Q:** Scripted plus one human-observed run, with the test evidence saved.
- **R:** The spec's V1 release gate.
- **Done:** (1) the CTO's approval changes the current Decision; (2) the agent gets "pause" with a diff; (3) the Acknowledgment is recorded; (4) the walkthrough notes are saved.

#### CF-OMX-05 Cross-project denial and cost measurement (1.5 d)
- **P:** Project B is denied, and the cost of the run is measured.
- **Q:** Denial tests on every path; measure storage, provider tokens and infrastructure for the run, compare with the modelled $11 to $30 a month.
- **R:** Validates the cost assumptions of the plan.
- **Done:** (1) every denial test passes; (2) measured cost is written beside the model.

**Out of scope for P11:** real OMNIX data before CL-1, modifying the live OMNIX system, load testing beyond a cold-start check.

## 6. Schedule

| Slice | Cumulative days | Calendar date if one person works 5 days a week from 11 Dec, no holidays removed |
|---|---|---|
| Gate 0 | 1.5 | 14 Dec 2026 |
| P0 | 10 | 24 Dec 2026 |
| P1 | 17.5 | 5 Jan 2027 |
| P2 | 32 | 25 Jan 2027 |
| P3 | 46 | 12 Feb 2027 |
| P4 and P5 | 64 | 10 Mar 2027 |
| P6 | 87.5 | 13 Apr 2027 |
| P7 | 104 | 5 May 2027 |
| P8 | 111.5 | 17 May 2027 |
| P9 | 126 | 4 Jun 2027 |
| P10 and P11 | 141.5 | 28 Jun 2027 |

There are 17 weekdays from 10 Dec to 1 Jan 2027 and 27 to 15 Jan. The full V1 was sized at 126.5 days (7 June 2027) and, since 2026-12-16, at 141.5 days (28 June 2027). The 30% range on 141.5 days gives finish dates from about 29 Apr to about 25 Aug 2027. The dates in the table are recalculated on the same basis (one person, 5 days a week from 11 Dec 2026, no holidays removed).

The plan's own estimate for Railway plus Google sign-in alone is 15 to 22 days (ADR-001). The same slice here (P0 core, P1, P3, P5 and the Railway parts of P10) comes to about 32 days. The difference is tests, documentation, the screens and the rules this project requires. If the ADR number were right, the total would still be well over the date.

What this means for the decision (this is for the CTO, nothing was changed):
- No cut keeps both the Railway and Google decisions (CON-20261209-2, -10) and fits 15 Jan. Gate 0 to P3 alone is 41.5 days.
- Candidates to defer inside full V1: CF-IAM-03 (1.5 days), CF-IAM-07 (1.5) and CF-DOC-03 (2.5), 5.5 days in all. They do not change the answer.
- Options were: (A) keep the full scope and move the date to about June 2027; (B) keep the date and reopen the scope or platform decisions, which means changing answers 1, 2 or 10; (C) add people, which changes the SOLO decision.
- **Decided on 2026-12-10: option A** (CON-20261209-25, Decision Log 2026-12-10). The target is about June 2027 and the planning figure is 7 June 2027. It is a planning figure, not a commitment date. On 2026-12-10 the milestones were: P3 about 8 Feb, P6 about 23 Mar, P9 about 14 May, P10 and P11 about 7 Jun. **On 2026-12-16 (CON-20261209-34) the CTO accepted the integration plan and the new features, and the planning figure became 28 June 2027:** after P3 the data is on Railway and people sign in (about 12 Feb); after P6 documents are versioned (about 13 Apr); after P9 agents get context (about 4 Jun); P10 and P11 close it (about 28 Jun). Still a planning figure, not a commitment date. The dates of 1 Jan and 15 Jan 2027 no longer apply.

## 7. Open items

| ID | Item | Affects | Default used here |
|---|---|---|---|
| O-1 | How does a module use data another module owns, for example Context needs approved Decisions and passages? | P2 to P9 | **Answered 2026-12-10 (CON-20261209-26):** the entry layer reads from one module and passes plain data to the next. Modules never call each other. The entry layer sits outside the modules and holds no business logic. Decision Log 2026-12-10. |
| O-2 | Is CF-14 (engineering lessons indexed by failure pattern) inside full V1? (review A9) | none yet | Not scoped. No feature, no days. Add only if the CTO says yes. |
| O-3 | Exact capabilities of each project role; which OIDC and session library | P1, P2 | Only the Reviewer permission is built. |
| O-4 | How an agent names its work (D-6): project plus Decision ids or a task label, no Feature entity | P9 | The default is used and not confirmed. |
| O-5 | Recovery targets, backup owner, Owner account recovery | P1, P10 | **Targets set 2026-12-10 (CON-20261209-28)** and replace ADR-001's proposal: consistency over availability; a database machine failure costs under one minute, data loss to be confirmed (needs synchronous replication, not yet confirmed with Railway); restore to any moment in the last 4 weeks; no downtime from a deploy or one app copy crashing; the cluster cost is approved before P10. **Still open:** the backup owner, Owner account recovery, and the effort of CF-OPS-04, which is not re-estimated. |
| O-6 | Retention periods and the compliance owner (review H5) | P6, P7 | None. Deletion is permanent after approval. Audit records are kept without limit. |
| O-7 | Where the module folders sit: `backend/modules/<name>` | all | Proposed. The approved terms table gives only `modules/<name>`. |
| O-8 | Virus scanning of uploads | P6 | Not built. |
| O-9 | A deletion request for a Document that an approved Decision cites | P6, P7 | **Answered 2026-12-10 (CON-20261209-27):** refused, naming the Decisions, until they are superseded. Proposed or rejected Decisions do not block. After deletion a superseded Decision shows its source as removed. |
| O-10 | CL-1 and the OMNIX schema | P11 | Synthetic data only. |

## 8. New names to register

Event names not in the approved table (all to be added to the events module): `agent-token.created`, `deletion.requested`, `decision.proposed`, `decision.superseded`, `conflict.suggested`, `version.indexed`, `version.indexing-failed`. Added to the approved terms on 2026-12-16 (CON-20261209-33, -34): Decision change, Steward, Importance, Request key, Version accepted, and Passage (table `passages`, in `modules/search`). Endpoints not in the approved table: `/api/v1/auth/*`, `/api/v1/accounts`, `/api/v1/limits`. Agent tool names are the plan's: `get_context`, `inspect_changes`, `propose_decision`, `acknowledge_update` (names may vary).

## 9. Next

1. CTO reads the Out of Scope lists and the remaining open items (O-2 to O-8, O-10; O-5 in part).
2. Done on 2026-12-10: O-1 and O-9 answered, option A chosen for the date, recovery targets set (O-5 partly: the backup owner and Owner account recovery remain).
3. Then, and not before: user journey, API contract, test strategy and test plan, task breakdown, Jira updates. Existing Jira stories are not changed by this document.
