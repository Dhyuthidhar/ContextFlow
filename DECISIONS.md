# Decision Log

This file records every architectural, scope, and process decision made on this project.
It exists so the team never has the same argument twice and new members understand
why the system is built the way it is.

**Who updates this:** The CTO (Dhyuthi S) for technical and scope decisions. The project is built solo.
**When to update:** Any time a decision changes a rule, a branch flow, a schema, or an architecture boundary.
Each entry is mirrored on the Confluence page "Decision Log" in the ContextFlow space.

---

## How to Write an Entry

[DECISION] — [Date]

What was decided: [One clear sentence]
Reason: [Why this decision was made]
Agreed by: [Names]
Affects: [Which modules or processes]
Linked Issue/PR: [Jira key or PR]

---

## Decisions

<!-- Most recent decision at the top -->

[DECISION] — 2026-12-16

What was decided: The CTO said "you calculate accordingly and go for it now, we can make changes in the v2 if we want". On that instruction the proposals of the integration plan and the safeguards are accepted as written, as a first version that can change later. (1) The safeguards of CON-20261209-30 and -31: anyone who may upload can raise a Document to Important and only the CTO can lower it; a Document cited by an approved Decision counts as Important; the accept screen lists the Decisions that cite the Version being replaced; a steward cannot accept their own upload; a steward who leaves the Project or is disabled loses the role at once; the CTO can still accept any waiting Version. (2) Flow 1 decisions D1 to D14 at the defaults of the integration plan: a small test inside CF-INF-03 decides between our own thin queue adapter and wrapping a library; the job queue is in PostgreSQL behind a port in core; the worker is a second process of the same Python service (D2); uploads are streamed with a 25 MB stop and encrypted in one pass (D3); passage text is stored in PostgreSQL, encrypted per Project key (D4); the entry layer composes the indexing pipeline, as a background sequence of plain data between modules (D5); one passages table or one partition per Project is decided by a measurement (D6); scanned PDFs fail with a reason (D7); licence policy: permissive licences are allowed, and AGPL, GPL, BSL or custom terms need the CTO's approval, with a CI check (D8); a Version being deleted while indexed has its indexing cancelled and cleaned up (D10); hybrid search stays out of V1 (D11); the term Passage, the table `passages` and the events `version.indexed` and `version.indexing-failed` are registered (D12); extraction and chunking stay inside Search (D14). D13 is accepted in principle (the master key is backed up outside Railway before the first real upload) and its owner is NOT named yet. (3) The plan moves from 126.5 to 141.5 days (+10.5 for the integration plan, +3 for CF-DOC-09, +1 for CF-DOC-10, +0.5 for the importance rule) and from 61 to 65 features. The planning figure moves from 7 June to 28 June 2027, as a planning figure and not a commitment date. (4) Flow 2 is treated as agreed, apart from the PM review of the journey.
Reason: The CTO delegated the calculation and asked to go ahead, with changes allowed in V2. The values are the defaults the CTO was shown, and every one is labelled my estimate or proposal in the documents. Nothing here changes who approves a Decision (CON-20261209-15, -23).
Agreed by: Dhyuthi S (CTO)
Affects: docs/features.md (totals, schedule, CF-INF-03, CF-DATA-02, CF-STOR-04, CF-SEARCH-02, CF-SEARCH-04, CF-DOC-05, -06, -07, -09, -10), docs/integration-plan.md, flow 1 and flow 2 drafts, docs/user-journey.md, CLAUDE.md, the build plan
Linked Issue/PR: Requirement answers CON-20261209-34

[DECISION] — 2026-12-16

What was decided: Five terms are added to the shared terms in CLAUDE.md: Decision change (`decision_changes`, event `decision.changed`), Steward (`document_stewards`, event `steward.named`), Importance (a column of `documents`), Request key (`request_keys`, in core) and Version accepted (event `version.accepted`). The importance rule and the steward rule are added to the project rules in CLAUDE.md. The two points marked open in the flow 2 draft stay open: which module owns `request_keys` (core is used as written), and whether `decision.changed` is a new event or `decision.approved` with a supersession field. The terms for passages (D12) are not part of this entry.
Reason: Flow 2, the importance rule (CON-20261209-30) and the steward rule (CON-20261209-31) need names that follow the pattern of the approved table. CLAUDE.md says a change to the list needs a new CTO answer and an update there.
Agreed by: Dhyuthi S (CTO)
Affects: CLAUDE.md shared terms and project rules; P6 Documents, P7 Decisions, core; docs/flows/decision-propose-approve-acknowledge-flow.md section 13
Linked Issue/PR: Requirement answers CON-20261209-33

[DECISION] — 2026-12-15

What was decided: The CTO's choices for flow 2 (propose, approve and acknowledge a Decision) are recorded. (1) Who owes an Acknowledgment: one change record per change, with an actor type (Member, Reviewer, CTO, agent token). (2) Two actions on one proposal at once: the approve or reject call carries the counter the CTO saw, checked together with the state in one conditional statement; an approval that replaces an older Decision also locks that row inside the same transaction; the first action wins and the second gets a clear message. (3) A source Version replaced while a proposal waits: the proposal is flagged "Source changed" and Approve is turned off; the CTO chooses "Use the new Version" or "Reject". (4) Two proposals for the same Decision: the later one is flagged "The Decision it replaces has changed"; the CTO sees them side by side and approves one. (5) An approval while an agent builds a context package: the package is built from one consistent view and carries a stamp; the pre-edit and pre-PR checks compare it and say "Cannot confirm your context is current. Pause." when it differs. (6) Repeat Acknowledgment: no change, "You already acknowledged this at [time]"; a removed Member's waiting items close as "Not acknowledged: removed on [date]" and stay in the Audit trail; a Member added back owes only later changes. (7) Same idempotency key with different content: refused with a message; same key and same content returns the first result. (8) Suggested Conflicts job: never blocks approval; 3 tries, then Failed with "Try again"; a late result goes to the Reviewers as Suggested. (9) CTO unavailable: proposals wait with their age shown, and after 3 days the CTO sees an in-app banner; nothing is approved or expired by time. A deputy was not chosen. Build details are labelled proposed in the flow and need the CTO's approval of the flow itself.
Reason: Each choice keeps the CTO's approval binding to what the CTO saw, keeps machine work from blocking or approving, and follows consistency over availability. Answers 15 and 23 are unchanged.
Agreed by: Dhyuthi S (CTO)
Affects: P7 Decisions, P8 Context, P9 Agent, the Audit trail, journey screen S12, docs/flows/decision-propose-approve-acknowledge-flow.md
Linked Issue/PR: Requirement answers CON-20261209-32

[DECISION] — 2026-12-15

What was decided: The CTO can name a Document steward, one Member of the Project for one Document. The steward accepts or rejects new Versions of that Document, which otherwise wait for the CTO. The CTO can name, change or remove the steward at any time. A steward cannot approve a Decision, approve a deletion, change a role or a token, or change who is steward. Those stay with the CTO. Every steward action is written to the Audit trail as "accepted by [name], steward, for the CTO". Not chosen for now: a per-Project approver who can also approve Decisions; a temporary deputy for a date range. The permission is kept general so that either can be added later by a new CTO answer. Proposed safeguards, not yet answered: a steward cannot accept a Version they uploaded; a steward who leaves the Project or is disabled loses the role at once; the CTO can still accept any waiting Version.
Reason: As the team grows, one CTO cannot accept every Version of every important Document, and developers take on more responsibility over time. A steward spreads the work for Versions only, and Decisions stay with the CTO, so CON-20261209-15 and -23 still hold.
Agreed by: Dhyuthi S (CTO)
Affects: P6 Documents (new feature CF-DOC-10, CF-DOC-05), P2 Access (membership check), journey screen S10, the Audit trail
Linked Issue/PR: Requirement answers CON-20261209-31

[DECISION] — 2026-12-15

What was decided: A Document has an importance, chosen when it is created. The uploader must answer "Is this Document important for this Project?", yes or no, with no default. For an Important Document, every new Version, whoever uploads it (the owner too), waits for the CTO's acceptance before it becomes current. For a Normal Document, the owner's new Version becomes current when it is indexed, recorded as "accepted by rule: Normal Document, owner". Anyone else's new Version still waits for the CTO. Restoring an older Version follows the same rule as an upload. This refines the owner rule of CON-20261209-8 and CF-DOC-05, under which an owner's revision needed no approval. Not chosen: the CTO accepts every new Version of every Document; the CTO marks trusted people whose revisions go live. Proposed safeguards, not yet answered: anyone who may upload can raise a Document to Important and only the CTO can lower it; a Document cited by an approved Decision counts as Important; the accept screen lists the Decisions that cite the Version being replaced.
Reason: Versions matter most for important files, and an owner who is new to the work may not judge a change well. The CTO accepts what matters while ordinary files stay quick. The risk is a wrong "No" at creation, which the proposed safeguards cover.
Agreed by: Dhyuthi S (CTO)
Affects: P6 Documents (CF-DOC-01, CF-DOC-05, CF-DOC-09), journey screens S9 and S10, P7 Decisions that cite a Version
Linked Issue/PR: Requirement answers CON-20261209-30

[DECISION] — 2026-12-10

What was decided: "Invisible AI". Machine work (search by meaning, suggested matches, suggested Conflicts, and later extraction or summaries) runs in the backend and is never presented as AI on screen. No chat box, bot icon, sparkle, typing animation, "thinking" state or words such as AI, assistant, smart or generated. The search is a plain search box and results are ordinary rows. What stays visible is where a statement came from: the citation (Document, Version, page), the evidence label, and the word "Suggested" on anything a person must confirm. Four conditions: (1) a person confirms any suggestion before it changes anything for agents or Members (CON-20261209-5 and -17); (2) machine work proposes and never approves, so a Decision or a deletion is approved only by the CTO (CON-20261209-15, -20, -21); (3) no model call on the lookup path, except embedding the query, which is cached and falls back to keyword search; all other machine work runs as queue jobs, and screens read stored results; (4) synthetic data only until the client confirms in writing (CL-1), model output is untrusted, and machine work counts against the per-person cost limits. Option C of the design conversation is chosen: one provider-neutral port in core, all machine work as queue jobs, results stored as "suggested" data. A separate service for it is not built.
Reason: Products that look like chatbots make people check every answer, and a pause makes them feel they are waiting for a machine. Speed and no setup are what make the product feel like it simply knows. ContextFlow's value is trust (current, cited, authorized), so the machinery is hidden and the source is not. Hiding the word is not the same as hiding uncertainty or provenance. Not showing it on screen does not remove the client's right to know where their data goes (CL-1), which is a separate document and not a screen.
Agreed by: Dhyuthi S (CTO)
Affects: the screen design and words, CF-INF-03 (the port), CF-DOC-03, CF-DEC-03, CF-SEARCH-02, P8 Context, P9 Agent, the prototype screens (known-debt D-20)
Linked Issue/PR: Requirement answers CON-20261209-29, docs/architecture.md section 2

[DECISION] — 2026-12-10

What was decided: When the network or the database is in doubt, ContextFlow chooses consistency over availability (the CAP choice of consistency and partition tolerance). Reads that decide access, approval or what is current go to the primary database, never to a replica or a cache. When the answer cannot be confirmed, the app refuses with "temporarily unavailable", and an agent's check answers "Cannot confirm your context is current. Pause." Recovery targets, replacing the unapproved ADR-001 proposal: (1) if a database machine fails, under one minute of downtime, with data loss still to be confirmed (zero loss needs synchronous replication, which is not yet confirmed with Railway); (2) if data is damaged, restore to any moment in the last 4 weeks; (3) a deploy or the crash of one app copy causes no downtime; (4) the cost of a high-availability cluster is checked and approved by the CTO before P10.
Reason: The product exists to give correct, approved context, and a stale answer is worse than a short outage. At about 15 developers read copies are not needed for speed. Railway's documentation describes a Postgres high-availability cluster (automatic failover, point-in-time recovery over about 4 weeks) but does not say whether replication is synchronous, so zero data loss is not claimed. The cluster supports only Railway's official Postgres image, so local test targets use the same image.
Agreed by: Dhyuthi S (CTO)
Affects: modules P1 to P10, features CF-OPS-04, CF-DATA-02 and CF-INF-03, agent check A3 in docs/user-journey.md
Linked Issue/PR: Requirement answers CON-20261209-28, docs/features.md O-5

[DECISION] — 2026-12-10

What was decided: The entry layer composes modules. It reads from one module and passes plain data to the next. Modules never call or import each other. The entry layer sits outside the modules and holds no business logic. It is `backend/mcp_server` today. The HTTP API layer is added to it by this decision, and its folder is fixed in feature CF-INF-03. This extends the 2026-12-07 decision that `backend/mcp_server` is the entry layer and not a module.
Reason: Context needs approved Decisions, passages and access checks that other modules own. Rule 2 (modules never import each other) is a BLOCK rule and is not overridden. As on 2026-12-07, the decision is that the entry layer is not a module, so the rule does not apply to it. If the entry layer grows business logic, or the playbook owners read this as an override of Rule 2, the decision is reopened.
Agreed by: Dhyuthi S (CTO)
Affects: modules P2 to P9, backend/mcp_server, the HTTP API layer, feature CF-INF-03
Linked Issue/PR: Requirement answers CON-20261209-26, docs/features.md O-1

[DECISION] — 2026-12-10

What was decided: ContextFlow keeps the full V1 scope (Gate 0 and P0 to P11) and the target date moves from 1 Jan 2027 (buffer 15 Jan 2027) to about June 2027. The planning figure is 7 June 2027. This replaces the dates in CON-20261206-1.
Reason: The scoping sizes the full V1 at 126.5 engineer-days, plus or minus 30%, for one person. There are 17 weekdays to 1 Jan 2027 and 27 to 15 Jan. No cut fits those dates without reopening the Railway and Google sign-in decisions of 2026-12-09. The 7 June figure assumes 5 days a week from 11 Dec 2026 and no holidays removed. It is a planning figure, not a commitment date.
Agreed by: Dhyuthi S (CTO)
Affects: the whole plan, the milestones P3, P6, P9 and P11, Jira epics CON-4 to CON-16
Linked Issue/PR: Requirement answers CON-20261209-25, docs/features.md section 6

[DECISION] — 2026-12-10

What was decided: ContextFlow uses the role model of ADR-001. Organization roles are Owner, Admin and Member, with project-specific permissions, and the CTO is the Owner. Owner and Admin can approve ordinary employee accounts. An Admin may propose an Admin promotion or demotion and the Owner approves it. Accounts move through the states pending, active and disabled. Approving a decision or a change to an approved requirement stays with the CTO only. A Reviewer is a project permission that can resolve conflicts but never approve.
Reason: ADR-001 already defines governance for employee accounts, and the CTO chose it over the smaller CTO and developer model. The exact capabilities of each project role are still open.
Agreed by: Dhyuthi S (CTO)
Affects: module P2 Access, account approval, every role check
Linked Issue/PR: Requirement answers CON-20261209-23 (replaces the organization roles in CON-20261209-9), ADR-001

[DECISION] — 2026-12-10

What was decided: An agent token is its own agent identity, owned by one developer. The developer creates it, and it reaches only the projects that developer can reach. The audit trail records both the token and its owner. A token can be revoked on its own. This refines the 2026-12-09 decision on sign-in and agent tokens, which said an agent acts as the developer.
Reason: The audit trail must tell an agent's action from a person's. ADR-001 forbids an agent impersonating a developer. A token owned by a developer keeps the personal-token answer and satisfies the ADR.
Agreed by: Dhyuthi S (CTO)
Affects: modules P2 Access and P9 Agent, the audit trail, every agent call
Linked Issue/PR: Requirement answers CON-20261209-22 (refines CON-20261209-3), ADR-001

[DECISION] — 2026-12-09

What was decided: The current template playbook (Surviant/template-playbook) is the authority for ContextFlow's rules. Anything ContextFlow does differently is recorded in this file, with a matching Decision Log page. Block rules (the Five Module Rules and the security rules) are never overridden.
Reason: One set of rules for every Surviant project, with the exceptions written down. The spec left the controlling playbook version open.
Agreed by: Dhyuthi S (CTO)
Affects: every rule check, every pull request
Linked Issue/PR: Requirement answers CON-20261209-12

[DECISION] — 2026-12-09

What was decided: ContextFlow V1 runs entirely on Railway: the app, PostgreSQL with pgvector, and S3-compatible object storage. Supabase is not used. The five existing migrations and the storage code are reworked for it. Access is enforced in the server, not in database policies.
Reason: Matches the plan (P3, P5, P10). It removes the tie to Supabase row level security and the service-role key, which are the causes of CON-183 and CON-184.
Agreed by: Dhyuthi S (CTO)
Affects: supabase/migrations, backend storage code, deployment, modules P3, P5 and P10
Linked Issue/PR: Requirement answers CON-20261209-10, CON-183, CON-184

[DECISION] — 2026-12-09

What was decided: Developers sign in with Google Workspace, company accounts only (@surviant.in). Supabase auth is not used for people. Coding agents use a personal token per developer: it expires, can be revoked, and gives the agent only what that developer can read. Refined on 2026-12-10: the token is its own agent identity (see the entry above).
Reason: Company accounts are the only users V1 needs, and a token tied to a person keeps every action attributable. The spec left reuse of existing authentication open.
Agreed by: Dhyuthi S (CTO)
Affects: modules P1, P2 and P9, all API and MCP access
Linked Issue/PR: Requirement answers CON-20261209-2 and CON-20261209-3, CON-182

[DECISION] — 2026-12-09

What was decided: Branch protection is not turned on for main, staging or dev. This supersedes the 2026-12-07 decision "nobody may bypass branch protection on main". CON-190 is closed as Won't Do. CI still runs on every pull request, and the CTO checks it is green before merging. The branch flow dev, staging, main stays.
Reason: The project is built solo. Nobody else can push, so protection would only restrict the CTO. Revisit if a second person or an automated tool gets write access to this repository.
Agreed by: Dhyuthi S (CTO)
Affects: main, staging and dev branches, all merges
Linked Issue/PR: CON-190

[DECISION] — 2026-12-07

What was decided: The existing migrations 001 to 005 stay without rollback scripts. The missing rollbacks are grandfathered as known debt D-13. Every new migration from now on has a tested rollback script before its PR is opened.
Reason: The five migrations are already applied to the prototype database. Writing rollbacks for them now has no value. New migrations are the moment the rule can be kept at no cost. This is grandfathering under the existing-project rule, not an override of a BLOCK rule.
Agreed by: Dhyuthi S (CTO)
Affects: supabase/migrations, all future migrations
Linked Issue/PR: docs/known-debt.md D-13

[DECISION] — 2026-12-07

What was decided: The terminal CLI `backend/cf.py` may use `print()` for its output. The no-print rule applies to every other Python file.
Reason: The file is a command line tool whose output is what it prints. A logger would be the wrong tool. The rule exists to keep stray debug prints out of services.
Agreed by: Dhyuthi S (CTO)
Affects: backend/cf.py
Linked Issue/PR: docs/known-debt.md D-11

[DECISION] — 2026-12-07

What was decided: Commit types allowed on this project are feat, fix, docs, test, chore, plus ci, perf and ui, in lower case. The format is `type: plain english description (#issue-number)`. Existing commit history is not rewritten.
Reason: The history already uses ci, perf and UI commits. Adding them to the list keeps the format honest without rewriting history. This overrides the playbook type list, which is a flexible rule.
Agreed by: Dhyuthi S (CTO)
Affects: every commit and PR title check
Linked Issue/PR: docs/codebase-audit.md decision 5

[DECISION] — 2026-12-07

What was decided: `backend/mcp_server` is the entry layer of the backend, not a module. It may call `file_processing`, `learning_engine` and `orchestrator` directly. Those three modules and `utils` must not import `mcp_server` or each other.
Reason: `mcp_server` is where requests enter and are routed to the modules, like a composition root. Rule 2 (modules never import each other) is a BLOCK rule and is not overridden. The decision is that `mcp_server` is not a module, so the rule does not apply to it. The four imports at `backend/mcp_server/tools.py:106,107,151,259` are therefore not a violation. If the entry layer grows business logic, this decision is reopened.
Agreed by: Dhyuthi S (CTO)
Affects: backend/mcp_server, backend/file_processing, backend/learning_engine, backend/orchestrator
Linked Issue/PR: CON-187, docs/known-debt.md D-06

[DECISION] — 2026-12-07

**Superseded on 2026-12-09 (see the entry above).** What was decided: Nobody may bypass branch protection on main. The rules apply to administrators as well.
Reason: CI is the only gate on this project and a bypass defeats it. The project is built solo, so the only person who could bypass is the CTO, who chose not to keep that option.
Agreed by: Dhyuthi S (CTO)
Affects: main branch, all merges
Linked Issue/PR: CON-190

[DECISION] — 2026-12-07

What was decided: All work goes to `dev` first, then `staging`, then `main`. `dev` is the branch pull requests are opened against.
Reason: Matches the flow already used on the Crawl and Eric-Demo projects and gives a place to test before main.
Agreed by: Dhyuthi S (CTO)
Affects: every branch and pull request
Linked Issue/PR: CON-23

[DECISION] — 2026-12-07

What was decided: The project runs in SOLO mode. The CTO builds end to end. The CI checks and the read-only reviewer report stand in for a second human reviewer. The Five Module Rules, the security BLOCK rules and the PM approval of tasks are never skipped.
Reason: One person builds this internal tool.
Agreed by: Dhyuthi S (CTO)
Affects: review process on every pull request
Linked Issue/PR: none
