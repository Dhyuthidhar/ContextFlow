# Build plan: order, milestones and gates

STATUS: DRAFT, version 1 (2026-12-16). The CTO asked for the plan to be calculated and gone ahead with, and said it can change in V2 (Requirement answers CON-20261209-34). It builds on `docs/features.md` (141.5 days, 65 features), `docs/integration-plan.md` section 7 and the flows in `docs/flows/`. All days are my estimates, plus or minus 30%. All dates are planning figures, not commitment dates.

**This plan starts no work.** Implementation, provisioning, migration and deployment are not authorized (ADR-001 section 8). Tasks are not created in Jira or GitHub until the PM approves them (CLAUDE.md). Nothing here uses real client data; OMNIX data waits for CL-1.

## 1. How the dates are counted

One person, five working days a week, no holidays removed, counted from 11 Dec 2026 as day 1. The same rule produced the 7 June 2027 figure on 2026-12-10, so the two plans compare fairly. Planning days spent since 11 Dec are not subtracted. When the build actually starts, the table in section 2 is recalculated from that day.

## 2. Order and milestones

| Step | Slice | Days | Cumulative | Planning date | What exists when it is done |
|---|---|---|---|---|---|
| 1 | Gate 0, the baseline | 1.5 | 1.5 | 14 Dec 2026 | The prototype baseline is trusted; the design system PR is settled |
| 2 | P0 Architecture (core, queue, worker) | 8.5 | 10 | 24 Dec 2026 | The shell modules plug into; the job queue; the library spike decided |
| 3 | P1 Identity | 7.5 | 17.5 | 5 Jan 2027 | People sign in with Google; sessions in HttpOnly cookies |
| 4 | P2 Access | 14.5 | 32 | 25 Jan 2027 | Projects, Members, Reviewer permission, Agent tokens, the membership check |
| 5 | P3 Persistence | 14 | 46 | 12 Feb 2027 | **Milestone 1:** data on PostgreSQL with no Supabase; people sign in |
| 6 | P4 Search and P5 Storage | 18 | 64 | 10 Mar 2027 | Encrypted storage, passages and search over synthetic data |
| 7 | P6 Documents | 23.5 | 87.5 | 13 Apr 2027 | **Milestone 2:** upload to indexed, Versions, importance, steward, deletion |
| 8 | P7 Decisions | 16.5 | 104 | 5 May 2027 | Propose, approve and acknowledge a Decision; Conflicts; sign-off |
| 9 | P8 Context | 7.5 | 111.5 | 17 May 2027 | Cited, current context packages |
| 10 | P9 Agent | 14.5 | 126 | 4 Jun 2027 | **Milestone 3:** agents ask for context and are told when to pause |
| 11 | P10 Operations and P11 Validation | 15.5 | 141.5 | 28 Jun 2027 | **Milestone 4:** the recoverable Railway deployment and the end-to-end run |

With plus or minus 30% the finish is between about 29 April and 25 August 2027. The OMNIX run in P11 cannot use real data until CL-1 is confirmed in writing.

## 3. Why this order

- **Core first.** The Five Module Rules cannot be kept without the registry, the event bus and the queue, and every later module plugs into them. The queue library decision (D1) is made here, behind the port, so nothing built later depends on the library.
- **Identity and Access before data.** Every read and write checks project membership, and a project id from a client is never proof of access. Documents and Decisions cannot be built safely before that exists.
- **Persistence before Search, Storage and Documents.** Those modules own tables and need the repositories, the migration runner and the failover behaviour.
- **Storage with encryption before the first real file.** The master key is backed up outside Railway before any real upload (D13).
- **Search before Documents.** The upload flow ends in passages, so the extractor, the splitting rule and the vector search come first, tested on synthetic data.
- **Documents before Decisions.** A Decision cites a Version and a location, and the importance and steward rules decide when a Version is current.
- **Decisions before Context and Agent.** A context package is built from approved Decisions, and the Acknowledgment rules belong to the Decision flow.
- **Operations and Validation last, but planned early.** The cluster cost is approved before P10 (CON-20261209-28), and the synchronous replication question is asked of Railway well before it.

## 4. Inside P0 to P6, the order of features

1. CF-INF-03 core, with the queue spike.
2. CF-DATA-04 migration runner, then CF-DATA-02 repositories with the reconnect behaviour.
3. CF-STOR-01, -02, -04 storage and encryption.
4. CF-SEARCH-01, -04, -02, -03 image check, chunker, search, cited retrieval. The vector latency measurement (D6) is here, on synthetic data.
5. CF-DOC-01, -02, -08, -06 the upload flow end to end on the fake bucket and the local database, then CF-DOC-04, -05, -07, and then CF-DOC-09 and -10.
6. The indexing pipeline is wired last, once the three pieces it joins exist.

## 5. Gates that must be passed

| Gate | Needed before | Who |
|---|---|---|
| PM approves the tasks | Any Jira or GitHub task is created, and any code is written | PM |
| PM reads the user journey as a first-time user (STATUS DRAFT today) | The journey is used for testing | PM |
| The flows are approved as a whole (flow 1 and flow 2 are drafts) | `api-contract` starts | CTO |
| Owner of the master key backup is named (D13) | The first real file is stored | CTO |
| Library spike result (D1) | The queue adapter is built | Tech work inside CF-INF-03 |
| Vector latency measurement (D6) | The `passages` layout is fixed | Tech work inside CF-SEARCH-02 |
| Cluster cost and synchronous replication answered | P10 starts | CTO, Railway |
| CL-1 confirmed in writing by the client | Any real OMNIX document is ingested | Client, through the PM |
| CI is green, with the import, event-string and licence checks | Every merge | CI |

## 6. What can slip, and what we would cut first

- The effort figures are estimates, plus or minus 30%. The largest uncertainties are the queue (CF-INF-03, 6.5 days), the extractor on real-looking PDFs (CF-SEARCH-04), and the Railway failover behaviour (CF-OPS-04).
- Candidates to defer inside full V1, if the date needs to move back: CF-IAM-03 (1.5 days), CF-IAM-07 (1.5) and CF-DOC-03 (2.5), 5.5 days in all (`docs/features.md` section 6), and CF-DOC-09 (3 days, version travel, naming and restore). None of these is cut today.

## 7. Still open

- The owner of the master key backup (D13), and the backup owner and Owner account recovery (features O-5).
- The Railway project name and region, the cluster cost check, and whether replication can be synchronous.
- The proposed Confluence comparison inside the app (a scheduled read-only check was set up instead; its Atlassian connector must be switched on by the CTO).
- Features O-2 to O-4, O-6 to O-8 and O-10.
- Flows 3 and beyond are not designed. A suggested next flow is the agent side: how an agent asks for context, the pre-edit and pre-PR check, and what it does when told to pause.
- PR #2 and PR #3 are still open, with bases that need the CTO's go-ahead to retarget.

## 8. Changes expected in V2

The CTO said V2 may change any of this. Likely candidates: the safeguards of the importance and steward rules, the length of the reminder (3 days), the Confluence comparison, a wider delegation (a per-Project approver, a temporary deputy), and hybrid search.
