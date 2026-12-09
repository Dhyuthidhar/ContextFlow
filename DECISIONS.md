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
