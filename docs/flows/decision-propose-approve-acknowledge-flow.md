# Flow 2: propose, approve and acknowledge a Decision

STATUS: DRAFT (2026-12-15), treated as agreed on 2026-12-16 apart from the PM review of the journey (CON-20261209-34). All eight failure scenarios have a CTO choice. Not final: the journey steps listed under "Needs doing" are not written and the proposed names are not yet registered. The choices are recorded as CON-20261209-32. `api-contract` must not start until this is approved.

Features covered: CF-DEC-01, CF-DEC-02, CF-DEC-03, CF-DEC-04, CF-DEC-05, CF-AUD-01 (P7); CF-CTX-02 (P8); CF-AGT-03, CF-AGT-04, CF-AGT-05, CF-AGT-06 (P9).

Labels: **[CTO]** the CTO decided it in the design conversation of 2026-12-10 to 2026-12-15 (recorded as CON-20261209-32); **[proposed]** my proposal, unanswered; **[open]** needs an answer.

Rules that apply throughout: only the CTO approves (CON-20261209-15); the first action wins and the second is rejected with a clear message (CON-20261209-13); consistency over availability (CON-20261209-28); Invisible AI (CON-20261209-29): suggestions appear only as "Suggested" and a person confirms.

## 1. Happy path

| # | Who | What happens |
|---|---|---|
| 1 | Member, or an agent through `propose_decision` | Proposes a Decision: title, statement, scope, source Version(s), evidence class. An agent sends an idempotency key; a retry makes one proposal. |
| 2 | Entry layer | Checks the session and Project membership, and that the source Version exists. "Test verified" needs a link or pasted output. Anyone in the Project may propose. |
| 3 | Decisions | One transaction: the Decision is saved as Proposed, an Audit event is written, `decision.proposed`† is published and a job is queued. |
| 4 | Worker | Finds related approved Decisions and passages (the entry layer composes Search and Decisions). Matches are stored as Suggested Conflicts and block nothing. |
| 5 | CTO | Opens "Waiting for you": statement, citation, evidence badge, Suggested Conflicts, Client sign-off field. |
| 6 | CTO | Approves or rejects with a written reason. The call carries the counter the CTO saw (section 3). First wins. |
| 7 | Decisions | One transaction: state, reason, time and approver saved; a Decision it replaces becomes Superseded; the change record and Audit event are written; `decision.approved` is published. |
| 8 | Agent | The next `inspect_changes` call compares digests (primary database). A relevant change answers "pause" with the difference; an irrelevant one only informs. An agent that never fetched the Decision is still flagged. If the answer cannot be confirmed: "Cannot confirm your context is current. Pause." |
| 9 | Members | The Inbox and banner list what each Member still owes. Acknowledging saves an Acknowledgment and an Audit event. An agent's Acknowledgment never counts for its developer. |

† Event name not in the approved terms table; added only after approval.

## 2. Who owes an Acknowledgment: one change record [CTO]

- One **change record** per change, written in the same transaction as the approval. Proposed name `decision_changes` (not in the approved terms: [open], like `passages` in flow 1).
- It holds the Decision, what changed (approved, superseded, rejected), the time, the CTO's reason, and **`actor_type`** (Member, Reviewer, CTO, agent token). For an agent token it also holds the token and its owning developer (CON-20261209-22).
- The Decisions module owns it. The Agent module owns `acknowledgments`. The entry layer joins them at read time and passes plain data.
- A Member owes every change in their Projects made after they joined, minus their own Acknowledgments. [proposed] A Member who is removed loses the list on their next call; past Acknowledgments stay in the Audit trail.
- Agents are flagged by the digest check at their next `inspect_changes` call, not by rows.
- Rejected here: one row per Member written at approval (A) and a queue job writing rows after approval (C).

## 3. Failure 1: two actions on the same proposal at once [CTO]

Cases: the CTO approves twice (two tabs, a double tap), or approves in one tab and rejects in another.

Decided: a combination of three mechanisms, each in its own place.
1. **Approve or reject:** the call carries the counter the CTO saw (an `If-Match` header, so the word Version stays free for documents). One conditional statement checks both the state (still Proposed) and the counter. If it changes nothing, the action loses.
2. **Supersession:** when an approval replaces an older Decision, the older row is also locked, always in id order, inside the same transaction, so two proposals cannot both replace the same Decision. The lock lasts milliseconds and ends at commit. CON-20261209-13's "no locks" means no lock while a person decides.
3. **Cost:** one small counter column on `decisions` and one header in the API contract.

Messages: already decided, "[Name] already approved this at [time]. Reason: ..."; changed after opening, "This proposal changed after you opened it. Review it again." Both attempts go to the Audit trail.

Needs doing: journey S12 step 4 has only the first message; add the second when the flow is approved.

Reason for the combination: today a proposed Decision cannot be edited or withdrawn (S12), so the risk is small, but only the CTO's approval must always bind to what the CTO saw, and adding the counter later would change the contract for every client.

## 4. Failure 2: the source Version is replaced while a proposal waits [CTO]

Case: a Decision is proposed from Version 2 of a Document. Before the CTO decides, a new Version becomes current (accepted by the CTO, or accepted by rule for a Normal Document, see CON-20261209-30).

Decided: option B. The proposal is flagged "Source changed" and Approve is turned off. The CTO chooses "Use the new Version" (the proposal is re-pointed to the new Version and the CTO reviews it again) or "Reject". Not chosen: A, a check only at the moment of approval (a small gap remains); C, automatic rejection (the proposer's work is lost without a person deciding).

How it is built [proposed]:
- The flag is set in the same transaction that makes the new Version current. An event subscriber in the same transaction marks every Proposed Decision that cites the replaced Version. The event name (proposed, not in the approved terms): `version.accepted`. It is added to the one events module (Rule 4) and is not a raw string.
- Approve also checks, in its conditional statement, that every cited Version is still current. If one is not, it fails with "This proposal cites a Version that has been replaced. Review it again." So the flag is a convenience for the CTO, and the check is the guarantee.
- The flag, the re-point and the reject each go to the Audit trail.
- Restore (CF-DOC-09) makes an older Version current again as a new Version, so it triggers the same flag.

Open [proposed]: a Version replaced by a Normal Document owner's upload sets the flag with no CTO involvement. That is intended, because the flag only protects the CTO from approving against an outdated source.

## 5. Failure 3: two proposals replace the same Decision [CTO]

Case: Ana and Ben each propose a replacement for Decision X. The CTO approves Ana's, so X is now Superseded. Ben's proposal still says it replaces X.

Decided: option B, the same pattern as failure 2. Ben's proposal is flagged "The Decision it replaces has changed" and Approve is turned off. Not chosen: A, refuse Ben's proposal outright; C, allow both so that Ben's silently undoes Ana's.

The CTO's screen [CTO, from the reply "the CTO needs to choose which one is which"]: when two or more Proposed Decisions replace the same Decision, they are shown together, side by side with X, each with its proposer, time and reason. The CTO approves one and rejects or re-points the others in one visit. Which one is "first" is not decided by the system; the first approval recorded wins the data (section 3), and the other proposals are flagged, never rejected for the CTO.

How it is built [proposed]:
- Approval locks the older Decision in the same transaction (section 3). After commit, every other Proposed Decision that names X is marked "Replaces a Decision that changed".
- "Replace the newer Decision instead" re-points the proposal to Ana's Decision, and the CTO reviews it again. Reject records the reason. Both go to the Audit trail.
- The proposers get an Acknowledgment-style notice in the inbox, by the change record of section 2.

## 6. Failure 4: a Decision is approved while an agent builds a context package [CTO]

Case: an agent asks for context for a task and the package starts to build from the approved Decisions. A second later the CTO approves a replacement. The package could mix the old and the new rule, or finish with the old rule and not know.

Decided: option B, build from one frozen view. Not chosen: A, check again at the end only (a short gap before the agent is told); C, hold approvals while a package builds (needs locks, which CON-20261209-13 rules out).

How it is built [proposed]:
- The whole package is read inside one database transaction with a consistent snapshot (`REPEATABLE READ`, read only) on the primary database (CON-20261209-28). It cannot mix the old and the new rule.
- The package carries a stamp, the digest of the approved Decisions it used, with the change counter at that moment.
- The pre-edit and pre-PR checks compare the stamp with the current one. If they differ, the answer is "Cannot confirm your context is current. Pause." with the changed Decisions listed. If the check itself cannot reach the primary database, it gives the same answer (CON-20261209-28).
- The approval is never held back. It commits, and the agent learns at its next check.
- No unapproved or draft content enters a package at any point (CLAUDE.md rule).

Open [proposed]: a package build that runs for a long time keeps a snapshot open. The build is bounded by the lookup limit of CON-20261209-14 (under 3 seconds), so this is not a cost at the planned size.

## 7. Failure 5: Acknowledgment twice, and a removed Member [CTO]

Cases: (1) a Member taps "Acknowledge" twice (two tabs, a double tap), or the Member and the Member's agent token both acknowledge the same change; (2) a Member is removed from the Project while changes still wait for their Acknowledgment.

Decided: option A. Not chosen: B, drop the removed Member's waiting items with no record; C, block removal until everything is acknowledged (a person who is leaving could not be removed).

- **Repeat:** a second Acknowledgment by the same actor changes nothing. The screen says "You already acknowledged this at [time]." One row per change record and actor, enforced by a unique constraint, so a double tap and two tabs resolve in the database (CON-20261209-13). Both attempts go to the Audit trail.
- **Person and agent:** these are two separate Acknowledgments (actor type, section 2). The person's is the one that is required (CON-20261209-16). The agent's never stands in for the person's.
- **Removed Member:** the waiting items close as "Not acknowledged: removed on [date]" and stay in the Audit trail. Their past Acknowledgments are kept. Removal takes effect on the next call (CON-20261209-18), so a removed Member's agent tokens for that Project stop at once.
- **Added back later:** the Member owes only changes made after they return. Items closed at removal stay closed.

How it is built [proposed]: the close at removal runs in the same transaction as the removal; the closed state is a value on the change record's Acknowledgment row, not a delete.

## 8. Failure 6: a retry with the same key and different content [CTO]

Case: an agent proposes a Decision with an idempotency key, the network drops before it hears back, and it retries. If the retry carries the same key but different content (for example "limit is 25 MB", then "limit is 10 MB"), what happens?

Decided: option A, refuse it. Not chosen: B, treat the new content as an edit (a proposal cannot be edited today, and the CTO may already be reading the first text); C, create a second proposal (one agent mistake can fill the CTO's queue).

- **Same key, same content:** returns the first result, nothing new is created.
- **Same key, different content:** refused with "This key was already used for a different proposal [id]. Send a new key to propose something new." Nothing is created or changed. The attempt goes to the Audit trail.
- **How it is built [proposed]:** the key is stored with a hash of the request content, scoped to the caller (the agent token or Member) and the Project, with a unique constraint on that scope and key. The check and the create happen in one statement, so two simultaneous retries resolve in the database (CON-20261209-13). A key is kept for a limited time; the length is not decided.
- **Open [proposed]:** a key kept for a limited time means a very late retry could create a duplicate. Duplicate proposals are caught by the CTO's side-by-side view (section 5) and by the suggested-match step, so the harm is small.

## 9. Failure 7: the Suggested Conflicts job fails or is slow [CTO]

Case: when a Decision is proposed, a queue job looks for passages in other Documents that may disagree with it. If the job is slow or fails, the CTO sees a proposal with no answer on conflicts.

Decided: option C. Not chosen: A, block approval until the check finishes (one stuck job would freeze the CTO's queue, and it breaks the Invisible AI condition that machine work blocks nothing until a person confirms); B, status only (a late result after approval would be seen by nobody).

- **Never blocks:** the CTO may approve while the check says Processing or Failed. The proposal screen shows the status in the allowed words: "Conflict check: Processing", or "Failed. Try again".
- **Retries:** the job tries 3 times, then shows Failed with a manual "Try again" button, as in flow 1 (decided there). Each attempt and each failure is an Audit event.
- **Late result:** if the job finishes after approval, the Suggested Conflicts show on the approved Decision, marked "Suggested", and go to the Reviewers' inbox. Nothing changes for agents or Members until a Reviewer or the CTO confirms a Conflict (CON-20261209-17).
- **Cost:** the job counts against the per-person cost limits (CON-20261209-29). Results are stored as suggested data, and the screen reads the stored result.
- **How it is built [proposed]:** a queue job behind the machine-work port in core (CF-INF-03); the job id and state are stored with the proposal. A job that has not finished within a time limit moves to Failed; the limit is not decided. A late result for a Decision that was meanwhile superseded is stored but not shown as a live suggestion.

## 10. Failure 8: the CTO is unavailable [CTO]

Case: the CTO is away or busy for days. Only the CTO approves a Decision (CON-20261209-15), so proposals wait. The risk was accepted earlier (E9: no deputy), and a deputy was not chosen for now (section 12).

Decided: option B, wait with a reminder. Not chosen: A, wait with the age visible only; C, a temporary deputy who can approve Decisions (would change answers 15 and 23 and the CLAUDE.md rule).

- **Always:** each proposal shows "Waiting for the CTO since [date], [n] days" to the proposer and to the CTO. The CTO's "Waiting for you" list sorts oldest first.
- **Reminder:** when a proposal is older than 3 days, the CTO sees an in-app banner, "[n] proposals have waited more than 3 days". There is no email in V1 (CON-20261209-6), so the reminder only helps once the CTO opens the app. The 3 days is the CTO's choice (2026-12-15).
- **Nothing automatic:** no proposal is approved, rejected or expired by time. Approved Decisions keep working for agents the whole time. Nothing proposed or draft is ever returned as current (CLAUDE.md rule).
- **Versions:** the steward of section 12 covers Versions only, so a Version of a Document with a steward is not stuck, but a Decision proposal is.

## 11. Needs doing before this flow is approved

- Done 2026-12-15: failures 1 to 8, the change record and the 3-day reminder are recorded as CON-20261209-32 (Requirement answers) and DECISIONS.md.
- Done 2026-12-15 (proposed, for PM review with the journey): journey S12 steps 3, 4 and 8 to 11, S15 steps 5 and 6, A3 step 7a and A4 step 4.
- Done 2026-12-16: the five names are approved and added to CLAUDE.md (CON-20261209-33).

## 12. Delegation: the Document steward [CTO]

The CTO asked (2026-12-15) whether approval and care of Documents can be delegated, because developers take on more responsibility as the team grows. Decided: option A, a Document steward (CON-20261209-31, CF-DOC-10). The steward accepts or rejects new Versions of one Document. Approving a Decision, approving a deletion, roles and tokens stay with the CTO (CON-20261209-15, -20, -21, -23), so this flow is unchanged: only the CTO approves a proposal, and failures 1 to 3 apply to the CTO alone.

Not chosen for now: a per-Project approver who can also approve Decisions (would change answers 15 and 23); a temporary deputy for a date range (would also answer failure 8 above, and would change the same answers). The permission is general, so either can be added later by a new CTO answer. Failure 8 therefore stays open.

## 13. Additions to the shared terms [CTO, 2026-12-16]

Approved by the CTO on 2026-12-16 (CON-20261209-33) and added to CLAUDE.md. The table below is the approved text. Earlier wording: not approved. CLAUDE.md says a change to the terms list needs a new answer from the CTO and an update there. Nothing in CLAUDE.md is changed by this proposal. All names follow the pattern of the approved table.

| Term | Meaning | Table | Folder | Endpoint | Event | Component |
|---|---|---|---|---|---|---|
| Decision change | One record of a change to a Decision, with who did it (actor type) | `decision_changes` | `modules/decisions` | `/api/v1/decisions/{id}/changes` | `decision.changed` | `DecisionChangeList` |
| Steward | The Member who accepts new Versions of one Document for the CTO | `document_stewards` | `modules/documents` | `/api/v1/documents/{id}/steward` | `steward.named` | `StewardField` |
| Importance | Whether a Document is important for its Project: important or normal | column of `documents` | `modules/documents` | part of `/api/v1/documents` | n/a | `ImportanceField` |
| Request key | A stored key and content hash that makes an agent's retry safe | `request_keys` | `core` (generic, knows no module) | n/a | n/a | n/a |
| Version accepted | A Version became the current Version | n/a | `modules/documents` | n/a | `version.accepted` | n/a |

Open [open]: which module owns `request_keys` (core is proposed because the store is generic); whether `decision.changed` is a new event or the existing `decision.approved` plus a supersession field. A Decision change is read by Acknowledgments in `modules/agent` through the entry layer, never by a direct import (Rules 1 and 2).
