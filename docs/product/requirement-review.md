# Requirement review: ContextFlow V1

Reviewed: 2026-12-09
Source: PRD draft `docs/product/prd.md` (Confluence page 24772711), the V1 spec `CONTEXTFLOW_V1_PRODUCT_AND_IMPLEMENTATION_SPEC.md`, and the Requirement answers page rows CON-20261209-1 to -14.
Not found: `docs/features.md`, project `CLAUDE.md`. Neither exists yet, so no Shared Metaphor was available. The spec's own terms are used.

Finding IDs: A = ambiguity, E = edge case, H = hidden business rule, C = concurrency, S = hidden assumption. Answers from the CTO carry their Requirement answers row ID.

## Ambiguities

| ID | Statement | What is unclear | Status |
|---|---|---|---|
| A1 | "A proposed change to an approved business rule requires CTO approval" (CF-06) | Who approves a new decision that replaces nothing? | Answered: CTO only. CON-20261209-15 |
| A2 | "Relevant updates pause affected work; irrelevant updates may only notify" (CF-11) | What makes an update relevant? | Answered: every member and every agent in the project is notified and flagged; the developer's acknowledgment is the required one. CON-20261209-16. The pause rule is derived in D-5 below. |
| A3 | "A context package contains project, feature, decision IDs" (spec 4.3) | There is no Feature or Task entity in the domain model (spec section 6). How does an agent say which feature it works on? | Open: derived default D-6, needs CTO to confirm |
| A4 | Decision has a "scope" (spec section 6) | Free text, or structured (project, module, feature)? Retrieval and conflict search depend on it. | Open: part of D-6 |
| A5 | "Present explicit conflicts" (CF-09) | Who or what finds a conflict? | Answered: the system suggests, a person confirms. CON-20261209-17 |
| A6 | Evidence classes: assumption, unknown, code-read, test-verified (CF-08) | Who sets the class? "Verified only when supported by executed tests": what proof does ContextFlow accept from an agent? | Open: derived default D-7 |
| A7 | "Project" (CF-01) | Who creates a project and adds members? The spec has no flow for it. | Open: derived default D-8 |
| A8 | Document "classification" (spec section 6) | What are the values? It should carry whether a document is client-owned. | Open: derived default D-9 |
| A9 | CF-14 lessons (P1 in the spec) | No module in the plan clearly holds it, and the spec gives only "first example". | Open: ask the CTO whether CF-14 is inside "full V1" |

## Missing edge cases

| ID | Edge case | What should happen | Status |
|---|---|---|---|
| E1 | A member is removed from a project while an agent holds a context package | Every read re-checks membership. A package never grants access by itself. | Derived D-1 |
| E2 | A person leaves and their Google account is deactivated | Their tokens stop working | Answered. Tokens last 30 days and end on revoke or when the CTO disables the person. ContextFlow does not watch Google. CON-20261209-18 |
| E3 | A file that cannot be read: scanned PDF with no text, encrypted PDF, empty file, corrupt file | The version is kept with status "failed" and the reason, visible to the uploader. It is never silently missing from search. | Derived D-2 |
| E4 | The provider that makes the search index is down, slow or over its limit | The version stays "processing" and is retried. Retrieval tells the agent that a document is not indexed yet. | Derived D-2 |
| E5 | An agent asks for context and no approved decision exists | The answer says "no approved context found", never an empty success and never draft content. | Derived D-3 |
| E6 | The CTO approves a decision whose source document version was replaced a moment ago | The approval is bound to the exact source version. If it changed, the approval is rejected with a message. | Derived, see C1 |
| E7 | A revision or decision is rejected | The rejected item is kept as "rejected" with the reason. The author may resubmit as a new version. | Derived D-4 |
| E8 | A document was uploaded by mistake and must be removed | Not decided | **Open, CTO is still thinking.** Leaning: a developer can delete their own upload. Undecided: whether that still holds once an approved decision points to it, and whether the CTO can delete anyone's. Blocks P5 and P6 scoping. |
| E9 | The CTO is away and every approval is waiting | Nothing can be approved. The CTO is the single approver (CON-20261209-15). | Accepted risk for V1. No deputy. Revisit if it hurts. |
| E10 | The same file is uploaded into two different projects | No cross-project deduplication, and no message that reveals the file exists elsewhere | Derived D-1, matches spec section 4.1 |

## Hidden business rules

| ID | Rule | Status |
|---|---|---|
| H1 | Provider calls cost money. A runaway agent or a big upload can run up a bill. | Answered: per-person daily limits on uploads and lookups, the CTO can raise them. CON-20261209-19 |
| H2 | "Important" access events go to the audit trail (CF-13). Which ones? | Derived D-10: every upload, version, decision change, approval, rejection, conflict action, acknowledgment, token create or revoke, purge, role change, and every context retrieval (project, user, decision IDs, no content). |
| H3 | A proposer must not resolve their own conflict | Derived D-11, with one exception: the CTO may act on their own items, as this is a solo project (decision "SOLO mode"). |
| H4 | Client-owned documents need a recorded authorization before they are ingested | Derived D-9. Until CL-1 is answered, only synthetic data is used (CON-20261209-4). |
| H5 | Retention and deletion periods, and who the compliance owner is | **Open.** The spec says to set them with the compliance owner, and none is named. The CTO can name one or decide the periods. |

## Concurrency risks

| ID | Scenario | Risk and mitigation | Status |
|---|---|---|---|
| C1 | Two people approve the same decision, or two revisions arrive together | First wins, the second is told clearly. Approval carries the version it was based on and fails if that moved. | Answered. CON-20261209-13. Version check is derived D-12. |
| C2 | Two identical files uploaded together | A uniqueness rule on project and checksum. The loser gets the existing document back. | Derived D-12 |
| C3 | An agent repeats a write after a timeout (propose, acknowledge) | Every write from an agent carries an idempotency key. The same key and payload returns the first result. | Derived D-12 |
| C4 | A context package is built while a decision is being approved | The package is read in one consistent snapshot and shows the digest it was built from. It never mixes old and new. | Derived D-12 |
| C5 | The file is stored but the database write fails, or the reverse | A status per version (uploading, processing, indexed, failed) and a cleanup job for orphans. | Derived D-2 |
| C6 | An action succeeds but its audit record fails | The audit record is written in the same transaction as the action. No action without a record, no record without an action. | Derived D-12 |
| C7 | A token is revoked while a request is running | That request may finish. The next call is refused. | Derived D-1 |

## Hidden assumptions

| ID | Assumption | Is it safe? |
|---|---|---|
| S1 | The Google Workspace admin can create the sign-in app for @surviant.in, and every developer has such an account | Probably true for staff. Contractors without a company account cannot sign in. Confirm none are needed. |
| S2 | Agents (Codex, Claude Code and others) can call a remote MCP service with a bearer token | Not yet verified. Today's MCP server is a local process started per request. Prove it in a short spike at the start of P9. |
| S3 | Railway Postgres supports pgvector, and Railway offers S3-compatible storage | Not verified here. Confirm in P0 before P3, P4 and P5 depend on it. |
| S4 | The existing PDF text extraction handles real requirement documents | Unknown. The prototype's parser has not been tried on OMNIX-style documents. Test with synthetic ones in P6. |
| S5 | An authorized OMNIX requirement source exists for the P11 run | Blocked by CL-1. The real OMNIX schema is open and the OMNIX team (STAX) is the source. |
| S6 | One person (the CTO) can handle all approvals within the 3 weeks | Accepted, see E9. |

## Derived defaults

These are not new decisions. They follow from the spec and the answers. They will be built this way unless the CTO objects.

- D-1: every read and write checks the caller's project membership at the time of the call. Tokens, packages and sessions grant nothing on their own. Revocation applies from the next call. Same-checksum files in other projects are never revealed.
- D-2: each version has a status: uploading, processing, indexed, rejected or failed. Failures show a reason. Retries are automatic and bounded.
- D-3: an agent always gets an explicit answer. If there is no approved context, it says so.
- D-4: rejected drafts and decisions are kept with the reason.
- D-5: a decision change is "relevant" to an agent when the old version is listed in the agent's last context package. Relevant changes pause the affected work until the developer acknowledges. Other changes only notify.
- D-6: an agent's context request names a project and one or more decision IDs or a free-text task label. Decisions carry a scope as free text plus a project. No Feature entity in V1. Needs the CTO to confirm.
- D-7: the evidence class is set by the uploader or the proposer and shown as such. "Test-verified" requires a link to a test result or a pasted run output. Nothing is checked automatically.
- D-8: the CTO creates projects and adds or removes members. A developer cannot create a project.
- D-9: a project carries a "client-owned" flag. If set, uploads are refused until an authorization note (and optionally an email) is recorded on the project.
- D-10: the audit list in H2.
- D-11: the proposer of a conflict or a decision cannot resolve it, except the CTO.
- D-12: concurrency rules C1 to C6.

## Answered by the CTO in this review

| Question | Answer | Row |
|---|---|---|
| Who approves a decision that replaces nothing? | The CTO only | CON-20261209-15 |
| Who is told when a decision changes? | Every project member and every agent in the project | CON-20261209-16 |
| How are conflicts found? | The system suggests, a person confirms | CON-20261209-17 |
| How long does a token live? | 30 days, ends on revoke or when the person is disabled | CON-20261209-18 |
| Is there a cost guard? | Yes, per-person daily limits | CON-20261209-19 |

## Open questions

For the CTO:
1. E8: removing a document uploaded by mistake. Leaning: a developer deletes their own upload. Undecided: after an approved decision points to it, and whether the CTO can delete anyone's. Blocks P5 and P6 scoping.
2. A3, A4, D-6: how an agent names the work it is doing (project plus decision IDs or a task label, no Feature entity). Confirm the default.
3. A9: is CF-14 (lessons) inside "full V1"?
4. H5: who is the compliance owner, and what are the retention periods?
5. S1: do any people who need access lack a company Google account?

For the client, through the PM:
- CL-1: does the OMNIX agreement allow storing and indexing OMNIX documents, and sending their text to OpenAI and Together AI?

For the OMNIX team (STAX):
- The real OMNIX schema and role permissions, needed for P11. Blocked by CL-1.

## Verdict

NEEDS CLARIFICATION. Five items are open (listed above). Only item 1 touches the design of modules that are in scope for early work (P5 and P6). CL-1 and the OMNIX schema block only P11. Items 2 to 5 are defaults that can be confirmed while scoping. Scoping can start for the other modules once item 1 is answered, and the report should be re-read before P5 and P6 are scoped.
