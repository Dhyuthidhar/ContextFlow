# Jira import for ContextFlow (project key CON)

`contextflow-jira-import.json` holds the V1 work as Jira issues:

- 13 Epics = Modules (Gate 0, then P0 to P11 from the implementation plan)
- 55 Stories = Features (ids CF-BASE, CF-INF, CF-AUTH, CF-IAM, CF-DATA, CF-SEARCH, CF-STOR, CF-DOC, CF-DEC, CF-AUD, CF-CTX, CF-AGT, CF-OPS, CF-OMX)
- 110 Tasks = one "Build" and one "Prove" task for each Feature

Every Story and Task is linked to its Epic with an `epic-link`. A Task names its Feature in its title and carries the feature id as a label.

Source: the Railway-first implementation plan and ADR-001 (PR #3, branch `codex/contextflow-v1-architecture-docs`) and the V1 product specification. Feature names follow the id ranges in the plan; the plan does not name each id, so check the names before you start work.

## Import

Jira admin: System > External system import > JSON. Map the users, issue types and statuses when asked.

CON is a team-managed project (its board type is "simple"). The JSON importer may not accept a team-managed project. If it refuses, tell the assistant and a CSV version will be made.

Nothing here sets due dates. The target date is 1 Jan 2027, with a buffer to 15 Jan 2027.
